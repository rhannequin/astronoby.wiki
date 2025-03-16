`Astronoby` depends on the gem [`ephem`](https://github.com/rhannequin/ruby-ephem) which provides a Ruby interface for JPL SPICE binary kernels.

These kernels are extremely precise ephemerides produced by the JPL and are the foundation of the data provides by Astronoby.

## Download an ephemeris

To download an ephemeris, you can either do it manually or use `ephem` by providing the name of the file.

### Manually

Ephemerides are available for download from the JPL public FTP interface: https://ssd.jpl.nasa.gov/ftp/eph/planets/bsp/

You can download any `.bsp` file. For the moment, Astronoby only supports the planets of the Solar System, and the Sun and and the Moon, so you need to download a _Development Ephemeris_, which starts with `de` (i.e. `de421.bsp`).

### With `Ephem`

If you already know the ephemeris you want to use, you can use `Ephem` to download and store it for you:

```rb
Ephem::IO::Download.call(name: "de421.bsp", target: "tmp/de421.bsp")
```

## Load an ephemeris

To compute the position of a Solar System body, you need to provide an ephemeris to extract the data from. You can use `Astronoby::Ephem` and load the file you downloaded.

```rb
ephem = Astronoby::Ephem.load("tmp/de421.bsp")
```

## How to choose the right ephemeris?

JPL produces many different kernels over the years, with different accuracy and ranges of supported years. Here are some that we would recommend to begin with:
- `de421.bsp`: from 1900 to 2050, 17 MB
- `de440s.bsp`: from 1849 to 2150, 32 MB

## How to limit weight and increase speed?

`Ephem` currently doesn't support producing an excerpt ephemeris if you are interested in a limit range of dates for the ephemeris of your choosing. However, `Astronoby` supports excerpt ephemerides.

If you are willing to use Python for this task, you can check the Skyfield library and follow their documentation on [Making an excerpt of an ephemeris](https://rhodesmill.org/skyfield/planets.html#making-an-ephemeris-excerpt).

As an example, the excerpt used in most of `Astronoby` specs was produces with the following command:

```
python -m jplephem excerpt 2025/01/01 2025/12/31 de440s.bsp de440s_2025_excerpt.bsp
```