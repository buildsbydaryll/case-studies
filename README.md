# Case studies

Short write-ups of real project work before launch. I explain what went wrong, what I chose, how I checked it, and what I traded away. 

I leave out identifying details and rewrite each snippet for the case study.

| Case study | In one line |
|---|---|
| [A contact form rate limit for parallel requests](rate-limit-under-concurrency.md) | Sliding windows, a PostgreSQL advisory lock per visitor, keyed IP hashes, and a six-request PostgreSQL test using a thread pool. |
| [A staging deploy with no new inbound ports or server keys in CI](staging-with-no-open-ports.md) | A tunnel for API traffic, rootless Docker under its own account, and a server that pulls its own deploys. |
