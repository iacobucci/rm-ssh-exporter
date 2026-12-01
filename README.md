# rm-ssh-exporter

A command-line tool for Linux hosts to export annotated PDFs from a **reMarkable 2** over SSH—without a physical USB-C cable—by leveraging `xochitl`'s internal web server via the same loopback mechanism used by [`ssh-explorer`](https://github.com/iacobucci/rm-ssh-explorer) and [`webinterface-onboot`](https://github.com/rM-self-serve/webinterface-onboot).

---

## Ecosystem & Prerequisites

`rm2-exporter` is designed to operate in the same device environment as **`ssh-explorer`** and **`webinterface-onboot`**:

1. **Passwordless SSH access** to the tablet (defaults to `root@remarkable`, configurable via `--host` or `RM2_HOST`).
2. **`xochitl` Web Interface enabled**:
   - `WebInterfaceEnabled=true` in `/home/root/.config/remarkable/xochitl.conf`.
3. **USB Carrier Bypass + `webinterface-onboot` on the reMarkable 2**:
   - Stock `xochitl` only starts its internal HTTP server on `10.11.99.1:80` when a USB-C cable is connected (`usb0` has carrier) and `10.11.99.1/32` is assigned.
   - To keep the internal HTTP server active over Wi-Fi / Tailscale without a USB cable, the device must have:
     - the `xochitl` carrier-check bypass patch applied (e.g., via `ssh-explorer/tools/toggle-webinterface-patch.sh`, which patches `/usr/bin/xochitl` at offset `0x32688c` with a backup at `/usr/bin/xochitl.stock_backup`), and/or
     - `webinterface-onboot` installed and enabled (`systemctl enable --now webinterface-onboot`), which ensures `WebInterfaceEnabled=true` and assigns `10.11.99.1/32` to `usb0` at boot.

---

## How the Loopback Hack Works

Instead of re-implementing reMarkable's `.rm` v6 stroke/text/highlighter renderer on the host, `rm2-exporter` delegates rendering to `xochitl` itself (`rm.docworker` + `xochitl_pdf_renderer`) over SSH:

```
Linux Host (rm2-exporter)
   │
   │  1. SSH: grep *.metadata ──▶ builds virtual folder/document tree
   │     (cached in ~/.cache/rm2-exporter/tree_<host>.json)
   │
   │  2. SSH: remote loopback script on reMarkable
   ▼
reMarkable 2 (over Wi-Fi / Tailscale SSH)
   ├── Ensures 10.11.99.1/32 is present on `lo`
   ├── Non-blocking check of `/proc/net/tcp` for `01630B0A:0050` (10.11.99.1:80 LISTEN)
   ├── `curl http://10.11.99.1/download/<uuid>/pdf`
   │       │
   │       ▼
   │   xochitl HTTP server (QtWebApp)
   │       └── rm.docworker + xochitl_pdf_renderer
   │           composites base PDF/notebook + .rm v6 annotations
   │
   └── Streams rendered `%PDF-` bytes back over SSH stdout ──▶ local `.pdf` file
```

### Key Details

- **Loopback IP & Non-Blocking Probe**: Mirroring `ssh-explorer`'s `setup_loopback_env()` and `probe_web_server()`, `rm2-exporter` ensures `10.11.99.1/32` is bound to `lo` and inspects `/proc/net/tcp` (`01630B0A:0050` in `TCP_LISTEN` state `0A`) before issuing HTTP requests.
- **Native Annotation Rendering**: Requesting `http://10.11.99.1/download/<uuid>/pdf` triggers `xochitl`'s built-in export pipeline, preserving all strokes, highlights, typed text, layers, and templates exactly as exported by the official USB web interface.
- **Timeouts & `rm.docworker` Behavior**:
  - Large annotated documents (e.g., 200+ pages) can take 1–2+ minutes for `rm.docworker` to render on the tablet's CPU, so `--timeout` defaults to `300` seconds.
  - If an HTTP request is aborted early, `rm.docworker` continues rendering in the background and concurrent export requests may receive `HTTP 408` until it finishes (or `xochitl` is restarted).
  - Immediately after `systemctl restart xochitl`, port `80` may open a few seconds before `xochitl` finishes loading its document index; `/download/...` requests during those first ~10–15 seconds can return `HTTP 400`.

---

## Installation & Zsh Completion

Make sure `rm2-exporter` is executable:

```bash
chmod +x /home/valerio/source/remarkable/rm2-exporter/rm2-exporter
```

### Enable Zsh `<TAB>` Completion

[`_rm2-exporter`](./_rm2-exporter) provides hierarchical path completion using `_multi_parts -i /` backed by the local metadata cache (`rm2-exporter --complete`), so typing:

```zsh
./rm2-exporter Sis<TAB>
```

expands folder names with a trailing `/` (e.g. `Sistemi\ in\ tempo\ reale/`), allowing you to press `<TAB>` again to select documents inside (e.g. `Sistemi\ in\ tempo\ reale/Slides`).

Add the following to your `~/.zshrc` (or run in your current `zsh` session):

```zsh
fpath=(/home/valerio/source/remarkable/rm2-exporter $fpath)
autoload -Uz compinit && compinit
source /home/valerio/source/remarkable/rm2-exporter/_rm2-exporter
```

Alternatively, symlink `_rm2-exporter` into a directory already in `$fpath` (e.g. `/usr/local/share/zsh/site-functions/_rm2-exporter`).

---

## Usage

```bash
# Check SSH connectivity, 10.11.99.1 loopback, port 80 listener, and HTTP readiness
./rm2-exporter status

# Sync/refresh local xochitl metadata cache (~/.cache/rm2-exporter/)
./rm2-exporter sync

# List folders and documents (-l shows UUIDs and types)
./rm2-exporter ls
./rm2-exporter ls "Sistemi in tempo reale" -l

# Export a single document (by virtual path or UUID)
./rm2-exporter "Sistemi in tempo reale/Slides"
./rm2-exporter "Sistemi in tempo reale/Slides" -o ~/Downloads/Slides.pdf

# Export all documents inside a folder recursively
./rm2-exporter -r "Sistemi in tempo reale" -o ./exported/
```

### Options

| Option | Description |
| --- | --- |
| `--host <user@host>` | Target SSH host (default: `$RM2_HOST` or `root@remarkable`) |
| `--refresh` | Force refresh of the local metadata cache before resolving paths |
| `-o, --output <path>` | Output PDF file path or destination directory |
| `-r, --recursive` | Recursively export all documents inside a folder |
| `--timeout <seconds>` | HTTP export timeout on the device (default: `300`) |
| `-l, --long` | Show UUIDs and item types (`DIR` / `DOC`) with `ls` |
