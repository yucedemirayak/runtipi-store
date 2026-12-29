# FreeCAD

Open-source parametric 3D CAD. It runs on the server and is used from the browser.

## Defaults

- Internal port: `3001` (HTTPS)
- Host port: app port (default `8395`)
- Program settings: `/config` (`APP_DATA_DIR/data/config`)
- Parts: `/config/Parts` (the **Parts folder** field, or `APP_DATA_DIR/data/parts` if left empty)
- Resource limits: 6 CPU threads, 4 GB of memory

## Usage

- Open the address with `https://`. Plain `http://` does not work.
- The container generates its own certificate, so the browser shows a warning on the first visit.
- Save your work under `/config/Parts`. Files saved outside `/config` are lost on update.
- The parts folder must already exist and belong to user ID `1000`. If you change it later, existing files are not moved.
- Do not use Quit inside FreeCAD: the program closes and leaves an empty screen. If that happens, restart the app from the Runtipi dashboard.
- Close the browser tab when you are done. An open session uses CPU even when idle.

## Security

Anyone who can reach the interface can become root inside the container. Do not expose it to the internet; use it only on your local network or over Tailscale. This is why the app is set to `exposable: false`.

## Graphics

The **Graphics** field selects what renders the image. The app does not start if the selected device is missing.

- **CPU only** (default): no graphics card is passed to the container.
- **First / Second Intel/AMD GPU**: passes `/dev/dri/renderD128` or `/dev/dri/renderD129`, for cards with open-source drivers.
- **NVIDIA**: passes all NVIDIA cards through CDI (`nvidia.com/gpu=all`). Not tested yet.

Old cards can be slower than the CPU. In a test with an Intel HD 3000, the GPU gave 4 fps and the CPU gave 39.

### NVIDIA setup

The server needs:

1. NVIDIA driver 580 or newer (595.80 or newer recommended)
2. NVIDIA Container Toolkit
3. A CDI definition, created with `sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml`
4. A recent Docker version with CDI enabled

`docker run --rm --device nvidia.com/gpu=all ubuntu nvidia-smi` should list the card before you select this option.
