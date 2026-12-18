# mide-ext-mach

Mach: coloring, the language server, build, run, test and debug. A [mide](https://github.com/briar-systems/mide) extension.

It may start: mach. mide names these when it asks before installing. It needs mide 0.5.0 or later.

## Runs

Each program the project builds, a `bin` artifact in `mach.toml`, is offered as a run named as its artifact, in `Run: Choose What Runs` (`Alt+F5`). It starts the program mach says that artifact writes, for the manifest's default target and profile: a `target` or `profile` setting waits on briar-systems/mach#5470. The one the `artifact` setting names is chosen, or else the manifest's default artifact, or else the only one, until you choose another. The list is read again as `mach.toml` is saved.

## Installing

From the Extensions panel in mide (`Extensions: Show`).

## Checking

`test/` holds coloring samples. Beside each sample, its `.paint` file puts a letter under every byte for the class it is colored as. `mide ext paint . test/<sample>` must print the same.

## License

MIT, see `LICENSE`.
