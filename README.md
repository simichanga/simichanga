## Sebastian Siminischi

Software engineer in Bucharest. I like systems work: wire protocols,
compilers, and code where latency matters. At my day job I keep Informix
systems behind thousands of post offices running and move them onto modern
tooling.

### Projects

**[orderbook-cpp](https://github.com/simichanga/orderbook-cpp)**: a limit
order book in C++26. It replays a full Nasdaq TotalView-ITCH trading day
(368 million messages, every book checked) at 2.4 million messages a second
on one core. It has per-operation latency percentiles, three price-level
layouts benchmarked against each other, and a lock-free SPSC queue.

**[informix-odbc](https://github.com/simichanga/informix-odbc)**: an ODBC
driver for IBM Informix, written from scratch in C++26. It speaks the
undocumented SQLI wire protocol directly, which I worked out from recorded
traffic, so it needs no Client SDK, just one shared library. The same
protocol layer runs as a gRPC agent for Go.

**[waybill](https://github.com/simichanga/waybill)**: parcel tracking for a
fictional postal carrier, in Java 25 and Spring Boot. Scans come in over
RabbitMQ and are written in batched, deduplicated transactions, including
scans that arrive before the item they belong to. Partitioned Postgres, a
Redis cache that stays correct under concurrent writes, Keycloak sign-in,
and integration tests against the real services in Testcontainers.

**[backup-orchestration-platform](https://github.com/simichanga/backup-orchestration-platform)**:
backup orchestration in Go on top of restic: scheduling, inventory,
verification and retention, with plugins for PostgreSQL, MariaDB,
filesystems and Informix. It runs daily backups in production.

**[similang-py](https://github.com/simichanga/similang-py)**: a small
statically typed language compiled to native code through LLVM, with
generics, a standard library written in the language, DWARF debug info and
a profile-guided optimiser whose benchmarks are published as measured,
including where it does not help.

### Mostly working in

C++, Java, Go, Python. Linux, CMake, Docker, GitHub Actions, LLVM,
PostgreSQL, RabbitMQ, Redis, Informix, gRPC.

### Contact

[LinkedIn](https://www.linkedin.com/in/siminischiasebastian) or
[siminischi1234@gmail.com](mailto:siminischi1234@gmail.com)
