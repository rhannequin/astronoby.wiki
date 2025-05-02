## Quick Start

### Download an ephemeris

You only need to run this once, it will download and store an ephemeris on your file system.

```rb
Ephem::IO::Download.call(name: "de421.bsp", target: "tmp/de421.bsp")
```

You can learn more about ephemerides on the [Ephem page](https://github.com/rhannequin/astronoby/wiki/Ephem).

### Load an ephemeris

```rb
ephem = Astronoby::Ephem.load("tmp/de421.bsp")
```

### Define a time and create an `Instant` object from it

```rb
time = Time.utc(2025, 6, 19, 12, 0, 0)
instant = Astronoby::Instant.from_time(time)
```

You can learn more about time scales on the [Instant page](https://github.com/rhannequin/astronoby/wiki/Instant).

### Instantiate a Solar System body's object

```rb
jupiter = Astronoby::Jupiter.new(instant: instant, ephem: ephem)
```

You can learn more about planets and bodies on the [Celestial Bodies page](https://github.com/rhannequin/astronoby/wiki/Celestial-Bodies).

### Define an observer from geographic coordinates

```rb
observer = Astronoby::Observer.new(
  latitude: Astronoby::Angle.from_degrees(48.83661378408946),
  longitude: Astronoby::Angle.from_degrees(2.3366748126024466),
  elevation: Astronoby::Distance.from_meters(65)
)
```

You can learn more about angles on the [Angle page](https://github.com/rhannequin/astronoby/wiki/Angle).

### Compute the topocentric position of the body as seen from the observer

```rb
topocentric = observer.observe(jupiter)
```

You can learn more about reference frames and positions on the [Reference Frames page](https://github.com/rhannequin/astronoby/wiki/Reference-Frames).

### Get the horizontal coordinates from the position

```rb
topocentric.horizontal.azimuth.str(:dms)
# => "+175° 34′ 28.2724″"

topocentric.horizontal.altitude.str(:dms)
# => "+64° 22′ 58.1084″"
```

You can learn more about coordinates on the [Coordinates page](https://github.com/rhannequin/astronoby/wiki/Coordinates).

### Get the rising, transit and setting times between two times

```rb
calculator = Astronoby::RiseTransitSetCalculator.new(
  body: Astronoby::Jupiter,
  observer: observer,
  ephem: ephem
)

events = calculator.events_between(
  Time.utc(2025, 5, 1),
  Time.utc(2025, 5, 3),
)

events.rising_times
# => [2025-05-01 06:35:35 UTC, 2025-05-02 06:32:26 UTC]

events.transit_times
# => [2025-05-01 14:34:34 UTC, 2025-05-02 14:31:31 UTC]

events.setting_times
# => [2025-05-01 22:33:37 UTC, 2025-05-02 22:30:39 UTC]
```

You can learn more about this calculator on the [Rise, transit and setting times page](https://github.com/rhannequin/astronoby/wiki/Rise,-transit-and-set-times).
