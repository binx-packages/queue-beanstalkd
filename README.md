# queue_beanstalkd

The jobs of BinX's [queue](https://github.com/binx-packages/queue) package, kept in [Beanstalkd](https://beanstalkd.github.io), written in BinX.

```sh
binx add github.com/binx-packages/queue
binx add github.com/binx-packages/queue-beanstalkd
```

```
import queue
import queue_beanstalkd

fn send_receipt(j: queue.Job) -> ! {
  print("receipt for order {j.payload}")
}

fn main() -> ! {
  let s = queue_beanstalkd.on_beanstalkd("beanstalk://127.0.0.1:11300")?

  queue.push(s, queue.job("send_receipt", "1043").on_queue("emails"))?

  queue.worker(s)
    .handle("send_receipt", send_receipt)
    .serve("emails", 4)
    .run()
}
```

Beanstalkd is a small, fast work queue: it hands each job to one worker, gives it to another if that worker doesn't finish in time, and keeps priorities and delays itself. Your job code is the same as on any other store; changing from PostgreSQL to Beanstalkd is changing the line that makes the store.

## Contents

- [Making the store](#making-the-store)
- [What works, and what Beanstalkd can't do](#what-works-and-what-beanstalkd-cant-do)
- [How it keeps jobs](#how-it-keeps-jobs)
- [Compared with Laravel's Beanstalkd queue](#compared-with-laravels-beanstalkd-queue)
- [Tests](#tests)
- [License](#license)

## Making the store

| | |
|---|---|
| `queue_beanstalkd.on_beanstalkd(url)?` | The store on the server at `url` (as the [beanstalkd](https://github.com/binx-packages/beanstalkd) package reads it: `beanstalk://host:port`). A pool of 4 connections puts jobs, and one connection per queue takes them. A server that's down fails here, with Unavailable. `store.close()` closes them all. |
| `queue_beanstalkd.on_beanstalkd_with(url, prefix)?` | The same, with a prefix in front of every tube: several apps on one server, or tests. |

A queue is a tube of the same name, so queue names (and the prefix) use what Beanstalkd allows in a tube's name: letters, digits and `- + / ; . $ _ ( )`, up to 200 characters. Another name fails when the job is pushed, with Invalid.

Workers in the program that pushed a job are woken at once; workers in other programs see it on their timer (`poll_every`, every second by default).

## What works, and what Beanstalkd can't do

Beanstalkd keeps jobs, not a table of jobs: it can't look one up by the queue's id, or list them. So this store passes [`queue.check_broker`](https://github.com/binx-packages/queue#stores-on-a-message-broker), the checks for stores on a message broker, rather than `check_store`.

**Works as on any store:** pushing (one job or many), delays and `at` times, priorities, time limits, retries with backoff (the attempt count, errors and meta carried along), jobs that fail for good, progress (`touch` gives a worker more time), `queue.counts` (from the tubes' own counters), `queue.clear`, and everything built on these: chains, workflows, schedules and the dashboard's counts.

**Needs a coordinator** (`store.with_coord(...)`, borrowing a Redis or PostgreSQL store's `coord`): unique jobs, rate limits, batches and running on one server only, which need a shared place for locks and counters that Beanstalkd doesn't have.

**Answers Unavailable:** `queue.find`, `queue.list`, and retrying, cancelling or deleting one job by id (`queue.retry`, `queue.cancel`, `queue.delete`). Dead jobs wait in the tube `<queue>.dead`, where `queue.counts` counts them and `queue.clear(s, name, "dead")` empties it; any Beanstalkd tool can look at them (beanstalkd-console, or the beanstalkd package's `peek_ready` and `kick`).

## How it keeps jobs

| The queue | In Beanstalkd |
|---|---|
| A queue | The tube `<prefix><queue>` |
| A job | A message whose body is JSON: the job's kind, payload, options and meta, its own id (Beanstalkd's id changes when a job is put again, the queue's doesn't), and the attempts before this message |
| Priority | The message's priority (0 is the most urgent) |
| Delay, or a time to run at | The message's delay (whole seconds, rounded up) |
| A job's time limit | Its time to run, plus one second: a worker stopped at the limit says so first |
| Taking a job | `reserve-with-timeout 0` on the queue's connection; the attempt is the body's count plus Beanstalkd's `reserves` for the message |
| Done | The message is deleted |
| Tried again later | Put again with the new count, errors and delay; then the old one is deleted |
| Failed for good | Put in `<queue>.dead` with its last error; the old one is deleted |
| A worker that stopped | Beanstalkd gives the job again once its time to run is over; past its tries, it goes to the dead tube, and what waits for it (a sequence, a batch) goes on |
| A body that isn't a job | Buried, out of the way |

Finished jobs aren't kept (`prune` has nothing to do), and stuck jobs need no rescuing: Beanstalkd's time to run does it.

## Compared with Laravel's Beanstalkd queue

| | Laravel (`beanstalkd` driver) | queue_beanstalkd |
|---|---|---|
| Delays, priorities, time to run | Delays and `retry_after`; priority fixed | All three, per job |
| Retries | `tries`, `backoff` | `tries`, backoff, attempt count kept across retries |
| Failed jobs | The `failed_jobs` table in your database | The tube `<queue>.dead`, with the last error |
| A worker that crashes | The job comes back after `retry_after` | The same, and counted as a try |
| Unique jobs, rate limits, batches | Need the cache and the database | Need a coordinator (`store.with_coord(...)`) |
| Looking up and listing jobs | No (Horizon is for Redis only) | No: `queue.counts` and the tubes' counters |
| Workers woken on a push | No: they block on `reserve` | Yes in the same program; others poll |

Go's and Rust's Beanstalkd libraries (kr/beanstalk, the beanstalkd crate) are clients, not queues: retries, dead jobs and workers are yours to write. The [beanstalkd](https://github.com/binx-packages/beanstalkd) package is that client for BinX.

## Tests

```sh
./test.sh          # starts Beanstalkd 1.13 in Docker, runs the tests with 100% coverage
./test.sh --all    # 1.12 and 1.13
```

The tests run `queue.check_broker` against a real server, two stores sharing a queue (every job runs once), touching, a job given again past its tries, odd messages, and pretend servers for connections that break.

## License

[Apache License 2.0](LICENSE).
