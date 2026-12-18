# mide-ext-mach

Mach: coloring, the language server, build, run, test and debug. A [mide](https://github.com/briar-systems/mide) extension.

It may start: mach. mide names these when it asks before installing. It needs mide 0.7.0 or later.

## Tasks

Each program the project builds, a `bin` artifact in `mach.toml`, is offered as a task of the run group named as its artifact, in `Run: Choose What Runs` (`Alt+F5`) and the Tasks view. It needs `build`, and starts what that build wrote of the artifact, so it follows the `target` and `profile` settings. The one the `artifact` setting names is chosen, or else the manifest's default artifact, or else the only one, until you choose another. The list is read again as `mach.toml` is saved. It needs mach 8.18.0 or later, whose build names each file it writes by its artifact.

## Installing

From the Extensions panel in mide (`Extensions: Show`).

## Checking

`test/` holds coloring samples. Beside each sample, its `.paint` file puts a letter under every byte for the class it is colored as. `mide ext paint . test/<sample>` must print the same.

## License

MIT, see `LICENSE`.
