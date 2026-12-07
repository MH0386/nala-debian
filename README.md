# nala-debian

Packages [nala](https://gitlab.com/volian/nala) as Debian packages with [lx](https://github.com/ranjithrajv/lx), a Rust rewrite of debian-multiarch-builder. nala 0.18 and later is a Rust program. It links the system `libapt-pkg` through the [rust-apt](https://gitlab.com/volian/rust-apt) crate, the same way a Python extension links a C library with `cffi`. A musl static binary is not an option: the executable has to load the distro's `libapt-pkg` at runtime.

Upstream publishes its own `.deb` files for Debian Sid and Ubuntu 24.04. This repo builds from the GitLab source tag (`v0.18.3` and later) so each suite gets a binary linked against that suite's glibc and `libapt-pkg` soname.

## Why one container per suite

`lx build` in source mode compiles once on the machine it is running on, then wraps that same binary into a `.deb` for every suite you list. The suite name in the filename changes. The linked libraries do not. A binary built on a new distro will not start on an older one.

The GitHub Actions workflow builds each suite inside a container of that suite and passes `--distributions <suite>` so the package label matches the system that compiled it. amd64 runs on `ubuntu-24.04`. arm64 runs on `ubuntu-24.04-arm`.

## Suites

| Suite | Image | In the matrix |
| --- | --- | --- |
| Debian bookworm | `debian:bookworm` | yes |
| Debian trixie | `debian:trixie` | yes |
| Debian forky | `debian:forky` | yes |
| Debian sid | `debian:sid` | yes |
| Ubuntu jammy (22.04) | `ubuntu:jammy` | yes |
| Ubuntu noble (24.04) | `ubuntu:noble` | yes |
| Ubuntu resolute (26.04) | `ubuntu:resolute` | yes |
| Ubuntu questing (25.10) | — | no |
| Ubuntu stonking (26.10) | — | no |

**bookworm** and **jammy** do build nala 0.18.3. `Cargo.toml` sets `edition = "2024"`, which needs rustc 1.85 or newer (a floor, like `requires-python`). Bookworm's archive rustc is 1.63 and jammy's is 1.75, so the workflow installs a current toolchain with rustup inside the container. rust-apt 0.11.3 documents a minimum of libapt-pkg 2.0.2 and compiled here against jammy's apt 2.4.15 and bookworm's apt 2.6.1. Jammy has no `pkgconf` package (`pkg-config` is the name apt knows); the CI overlay accounts for that.

**questing** is omitted. lx records its standard-support end as 2026-07-01 and drops expired suites in `filter_expired_distributions`. Passing `--distributions questing` produces no package.

**stonking** (Ubuntu 26.10) is omitted. lx's Ubuntu list is jammy, noble, questing, and resolute. It does not know the name `stonking` yet.

## What gets published

Push a tag `v0.18.3` (or `0.18.3`), or publish a GitHub release for that tag. The workflow builds `.deb` files and attaches them to a GitHub release titled `nala 0.18.3` on tag `v0.18.3`. A manual run uploads the same files as artifacts. It attaches them to a release only if you set the `publish` input. Container steps run under bash: the images' `/bin/sh` is dash, which does not accept `set -o pipefail` or `[[ ]]`.

Filenames look like:

```text
nala_0.18.3-1+bookworm_amd64.deb
nala_0.18.3-1+noble_arm64.deb
```

The suite and architecture are in the name, so the files do not overwrite each other. `upstream_ref` in `package.yaml` is empty: lx uses the `--version` argument as the GitLab tag. Tags on GitLab keep the `v` prefix. The Debian version drops it.

lx is installed from [ranjithrajv/lx](https://github.com/ranjithrajv/lx) at commit `cbebafbf9a86ac875607ea4e7152f959d24592ae`. That repository has no release tags yet. The workflow caches the rustup toolchain and the lx build per suite and architecture. lx's composite action is not used: it compiles once and packages every suite from that one binary, and it has no input for a single suite.

## Install

Pick the file for the suite you are actually running, then install it with `apt` so dependencies are pulled in:

```sh
sudo apt install ./nala_0.18.3-1+noble_amd64.deb
nala --version
```

`apt install ./file.deb` is the right command. `dpkg -i` installs the file and stops when a dependency is missing.

The package Pre-Depends on `apt` and Depends on the shared libraries found on the build system (`libapt-pkg`, `libssl`, and so on). Use the bookworm build on bookworm and the noble build on noble. A Sid build links `libapt-pkg7.0` and will not install on bookworm or jammy, which still ship `libapt-pkg6.0`.

## Build one suite locally

Match the suite you pass to the system you are on. This example is bookworm, on a bookworm machine or in a bookworm container:

```sh
# rustup, if the distro rustc is older than 1.85
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain stable

# lx, pinned to the same commit as CI
git clone https://github.com/ranjithrajv/lx.git
git -C lx checkout cbebafbf9a86ac875607ea4e7152f959d24592ae
cargo build --release --locked --manifest-path lx/Cargo.toml

./lx/target/release/lx build package.yaml \
  --overlay .github/lx-ci-overlay.yaml \
  --version v0.18.3 \
  --distributions bookworm \
  --architectures amd64 \
  --install-build-deps \
  --output dist
```

`--overlay` replaces `build_depends` so lx does not apt-install the distro `rustc` (too old on bookworm and jammy) or the package name `pkgconf` (missing on jammy). Rust comes from rustup, which must be ahead of `/usr/bin` on `PATH`.

## `depends: apt` does not reach the .deb

`package.yaml` sets `depends: "apt"`. In lx `cbebafb`, `lib/sourcebuild.rs` does this:

```text
wrap_cfg.depends = compute_depends(...)
```

`compute_depends` returns only the shared-library relations when it finds any. The configured `depends` string is used only when that list is empty. nala always links `libapt-pkg` and `libssl`, so `apt` is dropped from `Depends`.

`apt` is not implied by those library packages. nala also runs apt tools such as `apt-config`. `predepends: "apt"` is a separate field, and that path does not overwrite it, so the built control file has `Pre-Depends: apt`. That is stricter than upstream nala, which uses `Depends: apt`. It is the relation lx still honors. Worth fixing upstream: source mode should append the configured `depends` to the shlibdeps list, not replace it.
