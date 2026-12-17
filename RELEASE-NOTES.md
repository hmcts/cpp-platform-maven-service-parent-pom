# Release notes

The latest framework release for each Java line. `service-parent-pom` is the parent of every context, so moving to a
new version here brings in the whole framework and platform chain underneath it. For the full history, see the
[CHANGELOG](CHANGELOG.md).

`service-parent-pom` and `cpp-platform-core-domain` are released together: always move to both, using the
core-domain version listed against the service-parent-pom release.

| Java line | service-parent-pom | core-domain (`coredomain.version`) | Branch |
|---|---|---|---|
| Java 17 | [17.104.8](#java-17-171048---2026-12-17) | 17.104.8 | `release/17.104.x` |
| Java 25 | [25.104.8](#java-25-251048---2026-12-14) | 25.104.8 | `release/25.104.x` |

## Java 25: 25.104.8 - 2026-12-14

Replaces 25.104.7.

### How to upgrade

Change your context's parent and core domain together:

```xml
<parent>
    <groupId>uk.gov.moj.cpp.common</groupId>
    <artifactId>service-parent-pom</artifactId>
    <version>25.104.8</version>
</parent>
```

```xml
<coredomain.version>25.104.8</coredomain.version>
```

No code or configuration changes are needed.

### What's in it

**Stuck streams fixed** ([PEG-3274](https://hmcts.atlassian.net/browse/PEG-3274), event-store 25.104.8)

The same fix as Java 17 17.104.7, described in full [below](#java-17-171047---2026-12-14): a redelivered,
already-processed event now drains the buffer from the stream's committed position, a delivery holds at most one
database connection at a time, an interrupted drain is finished by the redelivery, and a drain stops at a stream
error until the failed event is replayed. Streams that are already stuck still need their events replaying.

**Security fixes** ([PEG-3763](https://hmcts.atlassian.net/browse/PEG-3763), framework 25.104.9)

- guava 33.5.0-jre → 33.8.0-jre: [CVE-2026-102554](https://www.cve.org/CVERecord?id=CVE-2026-102554) (High)
- org.json 20251224 → 20260814: [CVE-2026-59171](https://www.cve.org/CVERecord?id=CVE-2026-59171) (Moderate)

A scan of every third-party version managed under this release found no other advisories, apart from the two already
accepted (snakeyaml 1.33, and the build-time-only maven-core 3.3.9).

**Jakarta SAAJ and JAX-WS for CXF 4** ([PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749), common-bom 25.104.7 and
parent-pom 25.104.6)

`saaj-impl` 3.0.6 and `jaxws-rt` 4.0.5 replace the javax versions, which were bundled into every WAR using CXF and
broke wss4j SOAP signing and encryption. The Jakarta `com.sun.xml.ws:jaxws-maven-plugin` 4.0.5 is now managed for
generating Jakarta XML Web Services 4 code.

**Activiti timers on time** (platform-libraries 25.104.8)

In contexts that use Activiti, a timer that was already due fired about 5 seconds late. Timers now fire straight
away (in sjp, case received to timer expired went from about 5.5 s to under 1 s).

**Latest-version enforcer rules compare only with the same Java line**
([PEG-3754](https://hmcts.atlassian.net/browse/PEG-3754), parent-pom 25.104.7)

The rules that check you are on the latest MoJ interfaces, core domain and service parent pom no longer count a
release on the Java 17 line as the latest.

**Optional: Micrometer metrics over OTLP** ([PEG-3740](https://hmcts.atlassian.net/browse/PEG-3740), framework 25.104.9)

Metrics can be exported over OTLP/HTTP to an OpenTelemetry collector instead of straight to Azure Monitor. It is off by
default; nothing changes unless `micrometer.metrics.exporters` is set to `otlp`.

### Versions underneath

| Project | Version |
|---|---|
| core-domain (released with this version) | 25.104.8 |
| platform-libraries | 25.104.8 |
| parent-pom | 25.104.7 |
| common-bom | 25.104.7 |
| event-store | 25.104.8 |
| framework | 25.104.9 |
| framework-libraries | 25.104.8 |
| file-service | 25.104.6 |

## Java 17: 17.104.8 - 2026-12-17

Replaces 17.104.7. If your context is on an older version, it also brings in everything in
[17.104.7](#java-17-171047---2026-12-14), including the stuck streams fix.

### How to upgrade

Change your context's parent and core domain together:

```xml
<parent>
    <groupId>uk.gov.moj.cpp.common</groupId>
    <artifactId>service-parent-pom</artifactId>
    <version>17.104.8</version>
</parent>
```

```xml
<coredomain.version>17.104.8</coredomain.version>
```

No code or configuration changes are needed.

### What's in it

**No lost viewstore updates when two deliveries drain the same stream**
([PEG-3778](https://hmcts.atlassian.net/browse/PEG-3778), framework 17.104.2 and event-store 17.104.5)

Since the stuck streams fix in 17.104.7, two JMS deliveries can take turns processing the events of one stream from
`stream_buffer`. An event listener's EntityManager lasts for the whole delivery, so a delivery that took the stream
back handed its handler the entities it had cached earlier, without reading them again. Its write then put back the
old values over the other delivery's changes, with no error. Where a handler deletes and saves an entity again, it
failed with `EntityExistsException` instead, leaving the stream stuck.

The framework's `EntityManagerFlushInterceptor` now clears the EntityManager after every event, so each event reads
the viewstore afresh. A new event-store test makes two deliveries take turns on one stream and checks that neither
loses the other's change. This affects event listeners with event stream self-healing on. Java 25 does not need the
change: its EntityManagers already start empty for each transaction.

### Versions underneath

| Project | Version |
|---|---|
| core-domain (released with this version) | 17.104.8 |
| platform-libraries | 17.104.8 |
| parent-pom | 17.104.7 |
| event-store | 17.104.5 |
| framework | 17.104.2 |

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
