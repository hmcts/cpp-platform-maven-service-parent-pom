# Release notes

The latest framework release for each Java line. `service-parent-pom` is the parent of every context, so moving to a
new version here brings in the whole framework and platform chain underneath it. For the full history, see the
[CHANGELOG](CHANGELOG.md).

`service-parent-pom` and `cpp-platform-core-domain` are released together: always move to both, using the
core-domain version listed against the service-parent-pom release.

| Java line | service-parent-pom | core-domain (`coredomain.version`) | Branch |
|---|---|---|---|
| Java 17 | [17.104.7](#java-17-171047---2026-12-14) | 17.104.7 | `release/17.104.x` |
| Java 25 | 25.104.8 (release notes to follow) | 25.104.8 | `release/25.104.x` |

## Java 17: 17.104.7 - 2026-12-14

Replaces 17.104.6.

### How to upgrade

Change your context's parent and core domain together:

```xml
<parent>
    <groupId>uk.gov.moj.cpp.common</groupId>
    <artifactId>service-parent-pom</artifactId>
    <version>17.104.7</version>
</parent>
```

```xml
<coredomain.version>17.104.7</coredomain.version>
```

No code or configuration changes are needed.

### What's in it

**Stuck streams fixed** ([PEG-3274](https://hmcts.atlassian.net/browse/PEG-3274), event-store 17.104.4)

A stream could get stuck with events left in `stream_buffer`, no `stream_error` and nothing on the DLQ. It happened
when a delivery failed after its event had already been processed and committed, for example when the database ran
out of connections. Artemis redelivered the event, the event store ignored it as already processed, and the buffered
events behind it were never applied.

Now:

- A redelivered, already-processed event drains the buffer from the stream's committed position, so the stream
  catches up on the redelivery.
- The buffer check runs outside the JMS delivery's transaction, so a delivery holds at most one database connection
  at a time. Before, it held two while draining the buffer, which made running out of connections more likely.
- A drain cut short by the 5-minute transaction timeout or a restart is finished by the redelivery.
- While a stream has a `stream_error`, the drain stops there and carries on once the failed event is replayed.

Normal event processing is unchanged, and performance tests showed no change in throughput. With the failure
reproduced on purpose 400 times, the old version left 400 streams stuck and the new one left none
([performance report](https://github.com/hmcts/cp-perf-test-monitor/blob/main/reports/cpp-context-hearing/peg3764-stuck-streams-fix-comparison.md)).

Streams that are already stuck are not fixed by the upgrade: a new event for a stuck stream is only buffered. They
still need their events replaying.

**Activiti timers on time** (platform-libraries 17.104.7)

In contexts that use Activiti, a timer that was already due fired about 5 seconds late. Activiti told its job executor
about the new job before the surrounding transaction had committed, so the job executor couldn't see it yet and waited
for its next poll. Timers now fire straight away (in sjp, case received to timer expired went from about 5.5 s to
under 1 s).

**Latest-version enforcer rules compare only with the same Java line**
([PEG-3754](https://hmcts.atlassian.net/browse/PEG-3754), parent-pom 17.104.7)

The rules that check you are on the latest MoJ interfaces, core domain and service parent pom no longer fail a Java 17
build because a newer Java 25 release exists.

### Versions underneath

| Project | Version |
|---|---|
| core-domain (released with this version) | 17.104.7 |
| platform-libraries | 17.104.7 |
| parent-pom | 17.104.7 (Java 17 parent-pom versions now follow the 17.104.x numbering; previously 17.10.x) |
| event-store | 17.104.4 |
| framework | 17.104.1 |
