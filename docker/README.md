# Running iDroid in Docker (`arm64` Linux)

Runs unmodified iOS (or watchOS) natively inside a standard `arm64` Linux Docker container — including macOS Apple Silicon hosts via OrbStack, Docker Desktop, or Colima.

## Requirements

- **`arm64` Linux host** (Linux ≥ 5.13, or hypervisor with PAuth disabled such as Apple Virtualization.framework / OrbStack)
- **≥ 8 GB RAM** allocated to Docker
- **~40 GB free disk** (for the persistent `idroid-data` volume)
- `--security-opt seccomp=unconfined` (required for `ikernel`'s `seccomp` trap filter and `process_vm_readv`)

## Quick start

```sh
docker compose up --build
```

On first start, the container automatically downloads the required iOS 27.2.1 (`iPhone14,7`) IPSW members (~10.8 GB) from Apple's CDN via HTTP Range requests, unpacks and prepares the rootfs with `fwprep install`, and boots `/sbin/launchd`.

Once running:
- **Interactive web viewer:** open http://localhost:8080 (click/drag for touch, buttons for Home swipe / Wake / Volume / Control Center)
- **Raw panel link (`tools/panel.py`):** TCP port `27042`
- **Raw audio link (48 kHz stereo PCM):** TCP port `27043`

## Optional: DNS bridge (`idroid-dns`)

`ikernel` includes a built-in `/etc/resolv.conf` UDP DNS fallback (`resolve4`) for plain Linux hosts. To expose it to iOS `Network.framework` (Safari, etc.), build `guest/dns` on macOS with Xcode (`scripts/build-dns.sh`) and mount it into the container:

```sh
-v ./build/guest-dns/idroid-dns:/opt/idroid/guest/idroid-dns:ro
```
