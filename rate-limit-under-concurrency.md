# A contact form rate limit for parallel requests

**Context:** the public website of a small web agency, with a Django API and PostgreSQL behind it. The contact form attempts to email the enquiry to the team after it passes the Cloudflare Turnstile bot check and the rate limit. I designed, built and tested this change. Client names, code and hosts are left out, and the snippet below is rewritten for this page.

## The problem

The first version allowed 5 enquiries per visitor per hour, in a fixed window that started with the visitor's first admitted request and reset an hour later. Reviewing it on staging found two faults:

- **The window reset all at once.** A visitor could send 1 enquiry, wait almost an hour, send 4 more just before the window reset and 5 just after, so 9 got through in a couple of minutes.
- **Nothing capped a whole day.** Five an hour, every hour, adds up to 120 enquiries a day from one visitor.

The first version already serialized each visitor's cache operations with a PostgreSQL advisory lock. I kept that lock.

## What I chose

- **Sliding windows.** For each visitor (one IP address), the limiter compares recorded admissions against two thresholds: 3 in the last 60 minutes and 10 in the last 24 hours. It measures both windows using the server clock.
- **Store admission times.** Each visitor's entry holds the timestamps saved by the last successful cache write. Each check discards timestamps outside the 24-hour window before counting either limit. A recorded admission keeps its slot even if the email attempt fails. The cache's `MAX_ENTRIES` is set to the largest signed 64-bit integer, which effectively disables eviction to make room.
- **Keep the per-visitor lock.** Before reading the entry, the request takes a PostgreSQL transaction-level advisory lock keyed on the first 60 bits of the visitor's hash, on the default connection under PostgreSQL's default READ COMMITTED isolation. The transaction releases the lock when it ends, before the app attempts email delivery. Requests with the same lock key wait for one another across worker processes. Requests with different lock keys can still contend when they delete the same expired cache rows.
- **The limiter stores no raw IP address.** The cache key contains an HMAC-SHA256 of the IP using a key derived from the application secret. A successful cache write gives the entry a 24-hour TTL. Each check tries to delete rows whose expiry predates the start of its database transaction. Expired rows can stay in storage until a later check. The application secret could be used to test candidate IPv4 addresses against a stored hash.
- **Count only after the bot check passes,** so failed bot checks don't use up a real visitor's allowance.

Simplified sketch (`lock_per_visitor`, `delete_expired`, `load` and `save` stand in for the advisory lock and the cache calls):

```python
WINDOWS = ((3600, 3), (86400, 10))  # (window in seconds, admission limit)

def try_record_send(visitor_key: str) -> bool:
    """Return whether the request may attempt delivery."""
    with transaction.atomic():
        lock_per_visitor(visitor_key)  # pg_advisory_xact_lock; released at commit
        delete_expired()               # compares expiry with the transaction start
        now = time.time()              # read after any wait for the lock
        stored = load(visitor_key)
        recent = []
        day_start = now - 86400
        if isinstance(stored, list):
            for timestamp in stored:
                if timestamp > day_start:
                    recent.append(timestamp)

        for seconds, limit in WINDOWS:
            window_start = now - seconds
            count = sum(1 for timestamp in recent if timestamp > window_start)
            if count >= limit:
                return False

        save(visitor_key, recent + [now], expires_in=86400)
    return True
```

I avoided a data migration by treating old counters as empty when the limiter next checked them.

## How I tested it

The PostgreSQL tests cover these cases.

- The 4th enquiry within an hour gets HTTP 429, and no email is sent.
- With a fake clock, a send becomes possible again exactly 60 minutes after the oldest of the last three, and not before.
- The 11th enquiry in a day gets HTTP 429 even when the visitor stays within the hourly limit.
- Another visitor's count is unaffected, and changing the name, email or message doesn't reset the count.
- One test submits six requests for the same visitor to a six-worker thread pool. Each worker uses its own database connection with real commits. The test asserts exactly three HTTP 200 responses and three HTTP 429 responses.
- The cache-row test checks that the key omits the raw IP and that the expiry is about 24 hours after the send.

## Trade-offs I accepted

- Visitors behind one shared IP, such as an office network, share one allowance. For an enquiry form that's acceptable; as the only throttle on a login form it wouldn't be.
- The limiter uses the connection address (`REMOTE_ADDR`) by default. With proxy trust enabled, it uses the Cloudflare IP header when present and falls back to the connection address when it is absent. Requests that fall back can share the proxy's allowance. Enable proxy trust only where the network ensures that the trusted proxy sets the header on requests reaching the API.
- A change to the server clock can shift when a recorded admission ages out of a window.
- The hash uses a key derived from the application secret, so rotating the secret starts every visitor's allowance afresh.
