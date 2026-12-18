# mide-ext-mach

Mach: coloring, the language server, build, run, test and debug. A [mide](https://github.com/briar-systems/mide) extension.

It may start: mach. mide names these when it asks before installing. It needs mide 0.5.0 or later.

## Runs

Each program the project builds, a `bin` artifact in `mach.toml`, is offered as a run named as its artifact, in `Run: Choose What Runs` (`Alt+F5`). It starts what the last build wrote for that artifact, which takes a mach whose build report names each output's artifact (briar-systems/mach#5465), from the release after 8.17.1. The one the `artifact` setting names, or the only one, is chosen until you choose another. The list is read again as `mach.toml` is saved.

## Installing

From the Extensions panel in mide (`Extensions: Show`).

## Checking

`test/` holds coloring samples. Beside each sample, its `.paint` file puts a letter under every byte for the class it is colored as. `mide ext paint . test/<sample>` must print the same.

## License

MIT, see `LICENSE`.
