# Loader

The **data loader** is a **Node.js** tool to load, list and remove data from the MongoDB database.

For this project, the following repo has been used:

https://github.com/mmb-irb/MDDB-loader/

## Dockerfile

The [Dockerfile](Dockerfile) starts from the `node:26-trixie-slim` image, clones a release of the loader and installs it with `npm`:

- With the `VERSION` build argument it clones the tag `v${VERSION}`.
- Without it, it clones the latest release, or the latest tag if there are no releases, or `master` if GitHub cannot be reached.

The image has no GROMACS and no conda: since v0.0.9 the loader reads `.xtc` trajectories by itself. The build stops with an error for a `VERSION` below 0.0.9, because those versions run `gmx dump` to read trajectories. The `--gromacs-path` option is still accepted, and ignored.

[Dockerfile.dev](Dockerfile.dev) builds the `master` branch instead.
