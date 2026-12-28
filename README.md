# Docker-Python3-Ubuntu

Dockerfile for the `ubuntu-python3.14` image: [Ubuntu 26.04](https://wiki.ubuntu.com/Releases) (the base is pinned by digest) with CPython 3.14 built from the [python.org](https://www.python.org/downloads/) source and installed in `/usr/local`.

This is the first image of the image chain of the manager project (see [Place in the chain](#place-in-the-chain)). The repository descends from [matthewfeickert/docker-python3-ubuntu](https://github.com/matthewfeickert/docker-python3-ubuntu); the BSD 3-Clause license in `LICENSE` keeps its copyright notice.

## Build

```bash
docker build -t kami.nx.fabricadigital.com.br:5000/ubuntu-python3.14:v1 .
```

It takes about 7 minutes on arm64, because CPython is compiled with `--enable-optimizations` and `--with-lto`.

| Build argument | Default | What it does |
|---|---|---|
| `PYTHON_VERSION_TAG` | `3.14.11` | The CPython version to download and build. Only the patch moves: the 3.14 series is a requirement of the product. |
| `LINK_PYTHON_TO_PYTHON3` | `0` | When `1`, links `python` and `pip` to `python3` and `pip3`. |

The `FROM` line pins `ubuntu:26.04` by digest, so two builds on different dates compile CPython against the same libraries. Updating the digest is a manual step, described in the project documentation.

## What the image has

- **CPython 3.14** in `/usr/local` (`python3`, `pip3`), built with optimizations, LTO and `--enable-shared`. The interpreter records `/usr/local/lib` as its rpath, because the Ubuntu image already ships a `libpython3.14.so.1.0` with the same name. `pip`, `setuptools`, `wheel` and `virtualenv` are upgraded at the end of the build.
- **Build tools and libraries** to compile Python extensions: `build-essential`, `pkg-config` and the `-dev` packages of bzip2, ffi, gdbm, lzma, zstd, ncurses, readline, sqlite, ssl, tk, uuid, zlib and cairo.
- **Libraries and programs of the product**: GDAL, the MySQL client and its development files, `libmagic`, `media-types` (`/etc/mime.types`), `libmediainfo`, `ffmpeg`, `jpegoptim`, `optipng` and `gettext`.
- **Chromium** (the real `.deb`, not the snap) from the `xtradeb/apps` PPA, for Selenium.
- **On arm64**, the `amd64` architecture and a few `amd64` libraries are added to the image.
- **A `docker` user** with passwordless `sudo`, `/home/docker/data` as the working directory and `bash` as the default command.

The complete list of packages is in the `Dockerfile`; the build of the interpreter is in `install_python.sh`.

## Place in the chain

This image is the first of three. Each one is in its own repository:

| # | Image | Repository |
|---|---|---|
| 1 | `ubuntu-python3.<x>`: Ubuntu and CPython (this repository) | `Docker-Python3-Ubuntu` |
| 2 | `ubuntu-publique`: the previous one plus Node and `known_hosts` | `docker-fabricadigital-ubuntu` |
| 3 | the `django` image: the previous one plus the project | `docker-project` |

The whole chain, the Ubuntu digest, and how to recreate the `pyenv` after changing the Python version are in the section "Trocar a versão do Python do ambiente" of the `CLAUDE.md` of the manager project.

Publishing the images to the registry (`docker push`, with `buildx` for amd64 and arm64) is a separate step, done by the owner of the registry. The command above only builds the image locally.
