# Local Linux builds and container tests

Reuse `dev`, the shared Ubuntu ARM64 VM. Its creation template is `~/.config/lima/dev.yaml`.

## Start

- Check `limactl list dev`. Run `limactl start dev` only if stopped. Remember whether you started it.
- If `limactl` is missing from `PATH`, use `/opt/homebrew/bin/mise exec -- limactl`.

## Build and test

- Use rootless `nerdctl` and BuildKit without `sudo`. From the project directory: `limactl shell dev nerdctl build -t <project>:<tag> .`.
- The VM mounts `~/workspace` and `~/.t3/projects` read-only at their macOS paths. If a tool writes to the source tree, copy the project to a temporary directory inside the VM.
- Use unique container names, image tags and ports to avoid conflicts with other sessions.

## Finish

- Remove only your own temporary resources. Keep shared images, volumes and build caches.
- Run `limactl stop dev` only if you started it and nobody else is using it. If unsure, leave it running.
