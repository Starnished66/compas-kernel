# Shipped kernels: provenance and corresponding source

The weekly build does **not** compile a kernel. HiBy images take `xImage` unchanged from their prepared base. V1 images use the
pinned zram-enabled kernel input described below; its stock device tree and vendor drivers are retained. This folder holds the source-side material (config fragments, patches,
module sources, pins); the kernel itself is GPL-2.0.

Upstream pin: `firmware/kernel/upstream.json` (kernel kit `e1c5915290197ba01297e3f7c53f37197e0b1f9c`,
Ingenic X1600 SDK `ingenic-linux-kernel4.4.94-x1600-v6.0-20240606`, Linux 4.4.94+).

## Kernel kit

The kit started as Jepl4r's hiby-custom-kernel. That repository is gone; its full history, with
our changes on top, is this repository's history, and the current kit is in `kit/`. The pinned
commits (`e1c5915`, `4c7d47e`, `5caa1fc`) are kit-only snapshots, so checking one out gives the
kit exactly as it was built:

```sh
git clone https://github.com/Starnished66/compas-kernel.git hiby-custom-kernel
git -C hiby-custom-kernel checkout e1c5915290197ba01297e3f7c53f37197e0b1f9c
```

A checkout cloned earlier from Jepl4r or from hiby-custom-kernel only needs
`git remote set-url origin https://github.com/Starnished66/compas-kernel.git`.

The Ingenic SDK archive is no longer downloadable from Ingenic. A copy with the same SHA-256 is
attached to this repository's [`sdk-x1600-v6.0-20240606`](https://github.com/Starnished66/compas-kernel/releases/tag/sdk-x1600-v6.0-20240606) release.

| Board | xImage SHA-256 | Origin | Config / patches here | Notes |
| --- | --- | --- | --- | --- |
| r1 | `d2e256cbe624eaca36e4b837534dbb7b6eb545d4ff9844f45e532f89703cc3f4` (3,149,888 bytes) | Compás build of the pinned kernel source plus `diagnostic-patches/compas-oops-code-alias.patch` and `patches/compas-usb-uac-feedback-rate.patch`, shipped in `staging-image-base`; the driver payload is HiBy R1 2.0 plus the 23 Compás module rebuilds (`firmware/r1_base_v2.json`) | `r1-parity.config`, `r1-optimized.config`, `compas-r1-brcmfmac.config` (experimental Wi-Fi only), `patches/`, `diagnostic-patches/`, `display-experimental/` | Build record below. |
| r3proii | `28f0494a0f6fffb938553eefa1cc08289ea1aca928d1e7f6ea072e8b477a34ab` (3,514,432 bytes) | Compás build of the pinned source | `configs/r3proii/*`, `patches/compas-dma-signed-gaps.patch`, `patches/compas-usb-dac-safety.patch`, `patches/compas-usb-uac-feedback-rate.patch`, `open-modules/r3proii.json` (config hash `9bb45e73...`) | Build record below. |
| r3ii_2025 | `fd77291ed961738bfeddbd1158a643e09bf6b46ba6b458bb1ea7da8bb7133065` (3,477,568 bytes) | Compás build of the pinned source | `configs/r3ii_2025/*`, `patches/` | Build record below. |
| tempotec_v1 | `e348a659e177a9ca46a2551e34081c4c7730a9b4011ee3be40b2feff748e6071` (3,604,544 bytes) | Compás build of kernel kit `4c7d47ede0bfa4b63528574817becc79d327bf9d` and the pinned Ingenic SDK | `configs/tempotec_v1/`, `tempotec_v1.json`; upstream compatibility patches, Zopfli compression | v1.4 beta refresh: 24 MiB LZ4 zram; statically reviewed, hardware validation pending beta testers. |

Kernel modules: `module-patches/` (radio lifecycle/input safety, reconstructed-driver safety, HiBy 2.0 fixes for cw2015, soc_aic and lcd_lg35583),
`open-modules/` (the open `gt9xx_touch.ko` for the R3 Pro II, source pin in its json), and the
vendor `.ko` files carried in each base image.

### R1 build record

| Artifact | SHA-256 |
| --- | --- |
| `xImage` (uImage, Linux 4.4.94+) | `d2e256cbe624eaca36e4b837534dbb7b6eb545d4ff9844f45e532f89703cc3f4` |
| compiled `.config` | `02f4645490ba261c903ea19057507eef36389a9b17e644825ba5f5122642c572` |
| `System.map` | `e244c1e2309383a727dcda7438aa1f16e5087edb62de0c5e8c42e1ad65e784dd` |
| `vmlinux` | `e30b59aef9e3e4025909ed0f5ba32330ab63b20ab80334467ff77fc34571d719` |
| `patches/compas-usb-uac-feedback-rate.patch` | `29773bdd33708f4db8dad22a6017df5215353979ef7d46005b2229f0d6551639` |
| embedded DTB (byte-identical to HiBy 1.8.b2 and 2.0) | `8e99b1a2a0b18c18ba4bfd7240689c570a629e665147249ac2d2095974b33751` |
| `diagnostic-patches/compas-oops-code-alias.patch` | `4da01000452a329502c782c64dc163dbec4c0d752347752eba8b635d8c3ecd21` |

The image check recorded that the uImage header and payload CRCs pass, the embedded payload equals the one
produced from the linked `vmlinux`, and the DTB is unchanged. The source tree is the pinned upstream
(above) with the local patches in `patches/` and the diagnostic patch listed here; the previous shipped kernel
differed from it only in the `traps.c` change of that diagnostic patch. The `.config` is the one of the
earlier shipped R1 kernel, unchanged. HiBy R1 1.8.b2 and 2.0 modules resolve against this `System.map`
(same vermagic, no modversions), which is what lets the HiBy 2.0 vendor modules run on it.
The exact upstream git commit used for this particular binary was not written down at build time.

### USB DAC feedback rebuild (v1.6.4)

All four kernels carry `patches/compas-usb-uac-feedback-rate.patch` (#244): the USB DAC reports
its real playback rate to the host. Each kernel was first rebuilt without the patch and checked
against the one it replaces (same `.config` and `System.map`; V1 also the same `vmlinux`), then
rebuilt with it. The patch only adds `feedback_ppm` and `rate_index` symbols: every export, the
`.config` and the embedded DTB are unchanged, so the vendor modules and the open
`gt9xx_touch.ko` still match. Build stamp: `root@compas`, `#1 PREEMPT Fri Nov 27 12:00:00 UTC 2026`,
`SOURCE_DATE_EPOCH=1795780800`. R3 kernels built in the kit container (`kit/docker/Dockerfile`).

| Board | xImage | `.config` | `System.map` | DTB |
| --- | --- | --- | --- | --- |
| r3proii | `28f0494a0f6fffb938553eefa1cc08289ea1aca928d1e7f6ea072e8b477a34ab` | `9bb45e736c084d1629649217b2980aa9e7449d8cea3bcb9082453a9dc090edfe` | `b9be7d6f6f66298deebbee9b480bde02ac0db98c3803b39f230aa9624568e608` | `6a7f3b2b...` (stock) |
| r3ii_2025 | `fd77291ed961738bfeddbd1158a643e09bf6b46ba6b458bb1ea7da8bb7133065` | `0fab5106065d4b1e14a80c6d1c4d1f537136468d5f09f08e6bd8469660b9f64b` | `aaaf8abd9b1e3c41481fcb33d568274d81261be0ced3fdc3b69bd1ada10568f6` | `8e99b1a2...` (stock) |
| tempotec_v1 | see `tempotec_v1.json` | | | |

r3proii: kit `build.sh --model r3proii --patch compas-dma-signed-gaps.patch --patch compas-usb-dac-safety.patch
--patch compas-usb-uac-feedback-rate.patch --fragment r3proii-parity.config --fragment compas-r3proii.config`.
r3ii_2025: the SDK tree whose unpatched build reproduced `System.map` `b54c61f2...` and `.config` `0fab5106...`,
with the patch applied and `make xImage`. tempotec_v1: `tempotec_v1-build.md` with the patch applied to
`/build/src` before building `vmlinux`.

Items marked "not recorded" or "unverified" are unknown to this repository today; they should be filled in
from the original build logs when found, or the kernels rebuilt and the hashes updated.

## Source requests

The exact upstream commit of the **r1** kernel build (its compiled `.config` is recorded above) is
**unknown** in this repository. For source or build details of any shipped kernel, open an issue on this repository
and the corresponding source will be provided; the pinned upstream is listed above.

### TempoTec V1 zram build

The source is the kernel kit at `4c7d47ede0bfa4b63528574817becc79d327bf9d` (see "Kernel kit" above),
using the same SDK archive pinned above. The complete configuration fragments are in
`configs/tempotec_v1/`; exact config, System.map, vmlinux, DTB and output hashes are in
`tempotec_v1.json`. No vendor module is replaced. All 30 modules passed static export/vermagic
checks; the stock device tree, 201 power-supply properties, five power-supply accessor functions
and ALSA rate table were checked against the build. These checks do not prove on-device behavior.

The stock V1 kernel has swap disabled. The replacement enables SWAP, ZSMALLOC, ZRAM and LZ4,
retains stock CIFS/SMB2, NTFS write support, keyrings, crypto-loop and CP936 filename defaults,
and uses the existing 24 MiB zram init helper. Zopfli 0.4.3 (15 iterations) compresses the exact
same kernel data more tightly than gzip; Kbuild regenerates the compressed boot image.
The resulting xImage remains smaller than the original stock kernel.

Rebuild using `tempotec_v1-build.md`. Build metadata and the
outer uImage timestamp are recorded in the registry. The `build-inputs` release contains
`v1-zram-xImage`, verified by `firmware/v1-kernel.sha256`. V1 beta testers are responsible
for the first hardware boot/audio/radio/suspend validation of this kernel refresh.

### USB native DSD backport

`patches/compas-usb-native-dsd.patch` backports current Linux USB DSD recognition and
ITF mode switching (upstream `d48723711bae9b8cdc56719c448ba42fef28cbee`). It retains
original fixed DAC entries, applies the upstream Playback Designs product boundary,
and adds known vendor RAW_DATA rules with upstream device exclusions, device entries
and Amanero firmware byte order. RAW_DATA from an unknown vendor is not assumed to
be DSD. The parser passes its raw flag internally, keeping
kernel structure layouts and exported interfaces unchanged.

Candidate builds are kept outside the shipped kernel directory until device testing.
PCM, DoP and native DSD transitions require hardware validation on each board; a DAC
that accepts an incorrect native stream may need the player's DoP or PCM setting.

`patches/compas-usb-audio-fixes.patch` adds contained USB clock, descriptor,
endpoint, probe and suspend fixes, current dongle interface resets and missing
MOONDROP/iBasso delays after DSD. Only built-in USB internals change; its private
`snd_usb_audio` suspend field becomes a counter. Device testing is required.

`patches/compas-bt-l2cap-fixes.patch` initializes L2CAP queues and preserves the
incomplete-configuration default during channel setup. Exports and public
structures stay unchanged; A2DP reconnect and suspend need device testing.
