# ⚡ 15 Redis Commands for When Queues Are Full, Memory Spikes, or Latency Hits

A practical, production-tested troubleshooting cheat sheet for DevOps engineers, SREs, and backend developers when Redis queues back up, writes fail with `OOM command not allowed`, or single-threaded latency spikes occur.

---

## 🔍 1. Queue Backlogs & Data Structure Inspection
When Redis is used as a message broker (Lists, Streams, or Sidekiq/Celery/BullMQ queues), consumer lag can silently consume gigabytes of RAM.

| # | Command | Description |
| :--- | :--- | :--- |
| **01** | `LLEN <queue_key>` | Check the exact backlog length of a List-based queue to see if consumers are falling behind. |
| **02** | `LRANGE <queue_key> 0 9` | Peek at the oldest 10 items in a stuck queue without popping or modifying them. |
| **03** | `XLEN <stream_key>` & `XPENDING <stream> <group>` | Check total Stream length and inspect unacknowledged messages stuck with dead consumers. |
| **04** | `redis-cli --bigkeys` | Scan the keyspace safely (using `SCAN`) to find massive queues, hashes, or sets eating up memory. |
| **05** | `MEMORY USAGE <key> SAMPLES 5` | Measure the exact byte footprint of a specific suspected bloated key or queue. |

---

## 🧠 2. Memory Saturation & OOM Diagnostics
When `used_memory` hits `maxmemory`, Redis either evicts active data or rejects all writes with `OOM command not allowed`.

| # | Command | Description |
| :--- | :--- | :--- |
| **06** | `INFO memory` | Check `used_memory_human`, `maxmemory_human`, and `mem_fragmentation_ratio` (>1.5 signals fragmentation). |
| **07** | `CONFIG GET maxmemory-policy` | Verify whether Redis is configured to evict keys (`allkeys-lru`) or reject writes (`noeviction`). |
| **08** | `INFO stats` | Compare `evicted_keys` vs. `expired_keys` to detect sudden eviction waves or memory pressure. |
| **09** | `UNLINK <huge_key>` | Asynchronously delete a massive queue or key in a background thread (never use blocking `DEL` in prod). |
| **10** | `MEMORY PURGE` | Ask the allocator (`jemalloc`) to reclaim dirty pages and reduce high memory fragmentation. |

---

## ⏱️ 3. Latency Spikes, Blocked Threads & Client Saturation
Because Redis executes commands on a single main thread, one expensive `O(N)` command or connection leak stalls every client.

| # | Command | Description |
| :--- | :--- | :--- |
| **11** | `SLOWLOG GET 10` | Retrieve the 10 slowest recent commands (in microseconds) to catch `KEYS *`, `HGETALL`, or heavy Lua scripts. |
| **12** | `INFO clients` | Check `connected_clients` and `blocked_clients` (e.g., workers waiting on `BLPOP` / `XREADGROUP`). |
| **13** | `CLIENT LIST` | Inspect active connections, idle times (`idle`), and output buffer sizes (`omem`) to find leaky clients. |
| **14** | `INFO commandstats` | Identify which command types consume the highest cumulative CPU time across your workload. |
| **15** | `redis-cli --latency -h <host> -p <port>` | Measure real-time round-trip event-loop latency to separate network lag from Redis CPU stalls. |

---

## 🚨 Quick Production Incident Mapping

* **`OOM command not allowed when used memory > 'maxmemory'`**: Check `INFO memory` and `CONFIG GET maxmemory-policy`. Either a queue is backing up without consumers (`LLEN` / `XPENDING`), or keys are missing TTLs.
* **Sudden Latency Spikes with Normal CPU**: Run `SLOWLOG GET 10`. Someone likely ran an `O(N)` command (`KEYS *`, `SMEMBERS`, or `LRANGE 0 -1`) that blocked the single command thread.
* **High Memory Fragmentation (`mem_fragmentation_ratio > 1.5`)**: Heavy write/delete churn in queues leaves gaps in allocator pages. Run `MEMORY PURGE` or schedule a rolling replica failover.
* **Client Timeouts / `ERR max number of clients reached`**: Run `CLIENT LIST` to check for missing connection pooling or stuck `BLPOP` consumers.
