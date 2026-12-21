# date/spring

Spring configuration for `InstantProvider`. `DateConfig` wires a `Clock` bean and a fully configured `InstantProvider` implementation from application properties. Nothing is registered automatically: import `DateConfig` from your own configuration.

Depends on [`date/core`](../core/README.md).

---

## What's in here

### `InstantProviderImpl`

The production implementation of `InstantProvider`. Delegates `now()` to a Spring-managed `Clock` bean, and reads zone/bounds from `InstantProviderProperties`.

Once `DateConfig` is imported (see [Setup](#setup)), you just inject `InstantProvider` wherever you need it:

```java
@Service
public class BookingService {
    private final InstantProvider clock;

    public BookingService(InstantProvider clock) {
        this.clock = clock;
    }

    public boolean isAvailable(Interval slot) {
        return slot.contains(clock.now());
    }
}
```

### Configuration properties

All properties are under the `foundation.date` prefix.

| Property | Default | Description |
|---|---|---|
| `foundation.date.zone` | `Europe/Copenhagen` | The time zone used for `getDate()`, `getDateTime()`, `zonedNow()` |
| `foundation.date.min-date` | `1970-01-01T00:00:00Z` | Lower bound for `InstantProviderUtils.requireWithinBounds()` |
| `foundation.date.max-date` | `2099-12-31T23:59:59Z` | Upper bound |

```yaml
foundation:
  date:
    zone: UTC
    min-date: 2020-01-01T00:00:00Z
    max-date: 2030-12-31T23:59:59Z
```

### `DateConfig`

The `@Configuration` class that registers the `Clock` and `InstantProvider` beans and enables `InstantProviderProperties`.

---

## Setup

The library does not use Spring Boot auto-configuration. Import `DateConfig` from a small configuration class in your application, so the wiring stays visible and under your control:

```java
@Configuration
@Import(DateConfig.class)
public class DateTimeConfig { }
```

To replace one of the beans, declare your own and mark it `@Primary`, for example a fixed `Clock`. If you want to own all of the wiring, skip the import and declare `Clock` and `InstantProvider` yourself.

---

## Dependency

```kotlin
implementation("io.github.wypeboard.foundation:spring-date:0.1.0")
```

Declare `spring-boot-autoconfigure` on your compile classpath (it is `compileOnly` in this module, so your application brings it):

```kotlin
implementation("org.springframework.boot:spring-boot-autoconfigure")
```

---

## Testing

In tests, swap the real provider for a mock and stub it with `@TimeAware`:

```java
@ExtendWith(MockitoExtension.class)
@TimeAware("2024-06-15")
class BookingServiceTest {

    @Mock InstantProvider clock;

    // @TimeAware stubs clock.now() → 2024-06-15T00:00:00Z automatically
}
```

See [`date/test`](../test/README.md) for full details.