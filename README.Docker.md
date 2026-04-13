# Running hw-smi in Docker (TrueNAS SCALE / Nvidia)

This fork ships a `Dockerfile` and `docker-compose.yml` so `hw-smi` can be run
as an interactive TUI inside a container, primarily targeting
**TrueNAS SCALE 24.10+ (Electric Eel)** with an **Nvidia GPU**.

## Prerequisites

- TrueNAS SCALE 24.10 or newer (native Docker + `docker compose`).
- The Nvidia driver enabled on the host via
  **System Settings → Advanced → GPU → Install NVIDIA Drivers**.
  TrueNAS configures `nvidia-container-toolkit` automatically, which mounts
  `libnvidia-ml.so.1` and `/dev/nvidia*` into containers that request a GPU.
- x86_64 host. The provided `Dockerfile` is x86_64-only (the NVML stub path
  is hard-coded to `x86_64-linux-gnu`).

## Build

```bash
git clone https://github.com/alivebe-a11y/hw-smi.git
cd hw-smi
docker compose build
```

You should see `Info: Nvidia GPU driver found! --> /usr/lib/x86_64-linux-gnu/libnvidia-ml.so`
and `Compiling for Nvidia GPUs:` in the build log. Resulting image:
`hw-smi:local` (~150 MB).

## Run

`hw-smi` is an interactive TUI. Use `docker compose run` (not `up`) so the
container is allocated a TTY and auto-removed on exit:

```bash
docker compose run --rm hw-smi             # default view
docker compose run --rm hw-smi --graphs    # line-graph view
docker compose run --rm hw-smi --bars      # bar view
docker compose run --rm hw-smi --help      # usage
```

Exit with `Ctrl+C`.

## Notes

- **No `sudo` needed inside the container.** Nvidia NVML works without
  elevated privileges; `sudo` is only required for Intel SYSMAN, which this
  image does not include.
- **UTF-8 locale is set** (`C.UTF-8`) so the ASCII-art block glyphs render
  correctly. If you see `?` characters instead of bars, your host terminal
  is not a UTF-8 terminal.
- **`NVIDIA_DRIVER_CAPABILITIES=utility`** is the minimum capability needed
  to expose NVML. No `compute` or `graphics` capabilities are requested.
- **Troubleshooting:** if `docker compose run` rejects the
  `deploy.resources.reservations.devices` block on an older Docker Compose,
  replace it with the legacy form:

  ```yaml
  runtime: nvidia
  environment:
    NVIDIA_VISIBLE_DEVICES: all
    NVIDIA_DRIVER_CAPABILITIES: utility
  ```

## Unsupported

- **AMD / Intel GPUs:** this image builds only the Nvidia backend. Adding
  AMDSMI or Intel Level-Zero SYSMAN would require different base images and
  host device passthrough (`/dev/kfd`, `/dev/dri`).
- **TrueNAS CORE (FreeBSD):** does not run Linux Docker natively.
- **aarch64 hosts:** change the stub symlink target in the `Dockerfile` to
  `/usr/lib/aarch64-linux-gnu/libnvidia-ml.so` and use an aarch64 CUDA base
  image.
