# FreeCAD

Open-source parametric 3D CAD. It runs on the server and is used from the browser.

## Defaults

- Internal port: `3001` (HTTPS)
- Host port: app port (default `8395`)
- Program settings: `/config` (`APP_DATA_DIR/data/config`)
- Parts: `/config/Parcalar` (the **Parts folder** field, or `APP_DATA_DIR/data/parcalar` if left empty)
- Resource limits: 6 CPU threads, 4 GB of memory

## Usage

- Open the address with `https://`. Plain `http://` does not work.
- The container generates its own certificate, so the browser shows a warning on the first visit.
- Save your work under `/config/Parcalar`. Files saved outside `/config` are lost on update.
- The parts folder must already exist and belong to user ID `1000`. If you change it later, existing files are not moved.
- Do not use Quit inside FreeCAD: the program closes and leaves an empty screen. If that happens, restart the app from the Runtipi dashboard.
- Close the browser tab when you are done. An open session uses CPU even when idle.

## Security

Anyone who can reach the interface can become root inside the container. Do not expose it to the internet; use it only on your local network or over Tailscale. This is why the app is set to `exposable: false`.

## Graphics card

`AUTO_GPU=false`: the CPU renders the image. In a test with an Intel HD 3000, the GPU was much slower (4 fps instead of 39).
