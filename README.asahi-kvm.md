# aquarat/qemu-reims-vgpu: macOS guests under KVM on Asahi Linux

This fork's `master` is **upstream QEMU** with two more lines of work merged
in. Nothing here is submitted upstream.

| layer | source | how it arrives |
|---|---|---|
| upstream QEMU | `https://gitlab.com/qemu-project/qemu.git` `master` | `git merge` |
| VMApple + Reims paravirtual GPU device | `steelbrain/qemu-reims-vgpu` `host-reims-vgpu-vmapple` | `git merge` |
| Asahi Linux KVM host support | commits on this `master` | direct commits |

## The GPU: Reims out of process

This QEMU contains no GPU device model. vmapple's GPU slot
(`-M vmapple,gfx-device=apv-gpu-proxy`) holds `apv-gpu-proxy`, a small device
that forwards the paravirtual GPU's registers, interrupts and guest memory to a
separate program, `reims-vgpu-backend` from aquarat/reims-vgpu, over a unix
socket, a shared memfd and eventfds
(`include/hw/display/apv-gpu-proxy-protocol.h`, MIT). Nothing from Reims,
metal2vulkan, Rust or Vulkan is built into or loaded by this QEMU. A crash in
the host GPU driver ends only the backend: the device stops the guest with the
reason (`on-backend-loss=stop`, the default), or resets it onto a fresh
backend (`reset`). That reset is requested as a subsystem reset, which
`-no-reboot` does not turn into a shutdown: a guest run with `-no-reboot`
survives losing its backend, and a reboot by the guest itself still ends it.
QMP sees no `RESET` event for it.

```sh
reims-vgpu-backend --socket /run/gpu.sock &
qemu-system-aarch64 -M vmapple,gfx-device=apv-gpu-proxy,aux-ram-share=on \
    -global apv-gpu-proxy.socket=/run/gpu.sock \
    -object memory-backend-memfd,id=ram,size=8G,share=on -M memory-backend=ram ...
```

Guest RAM must be fd-backed and shared (`memory-backend-memfd,share=on`,
`aux-ram-share=on`) so the backend can map it.

With `-global apv-gpu-proxy.udmabuf=on` (off by default), the device offers
the backend `/dev/udmabuf` when the backend asks for it (`APV_PROXY_UDMABUF`,
feature bit `APV_PROXY_FEAT_UDMABUF`): the backend then makes dma-bufs of
those memfds, a chunk at a time, and its GPU imports guest RAM instead of
copying it. The fd grants nothing the backend does not already hold, and the
backend needs no device node of its own. It is not offered when a memory
balloon is present (a udmabuf pins its pages, so a page the guest gives back
would go stale for the GPU). QEMU logs one line saying which. The experiment
repository's `launch-kvm.sh` does all of this when `GPU_BACKEND_BIN` is set,
and turns the offer on with `GPU_UDMABUF=1`.

The in-process Reims device (`reims-vgpu-mmio`, Reims linked into QEMU as a
Rust staticlib) is no longer in this branch. aquarat/reims-vgpu still builds it
from its `vendor/qemu` submodule, which pins the last commit of this repository
that has it (6740a49344).

## Code from other authors

- **vmapple GICv2m MSI frame** (`hw/vmapple/vmapple.c` `create_gicv2m`, the
  `macos-compat` property of `hw/intc/arm_gicv2m.c`), the apple-gfx
  PGMemoryMapDescriptor changes, the AES `MAX_LEN` change and
  `CONFIG_VMAPPLE=y`: Mohamed Mediouni's qemu-devel RFC v7 series
  "vmapple: make it work on the latest macOS release", patches 1–6, applied
  by Anees Iqbal in e181197cc2.
- **The original vmapple KVM work** (Anees Iqbal, 7f39007f9a) is rewritten:
  `target/arm/kvm-vmapple.c` serves the platform hypercalls and the vmapple
  machine wires the CPUs, PSCI and the register helper itself
  (5deca34b77, c9bd4dfb8f). His HVF-only changes (vGIC bases, NO_RAW cpregs,
  ISV=0 aborts) are reverted, so `target/arm/hvf/` is upstream's.
- **The virtio capability order for macOS 27 guests**
  (`x-ascending-capabilities` in `hw/virtio/virtio-pci.c`): the relinking
  from Anees Iqbal's d235e51310 in steelbrain/qemu-reims-vgpu
  (`reims-vgpu` branch), not its Apple vendor capability, whose "transport
  encryption disabled" flag makes a macOS 26 image's data-protected files
  unreadable.
- **Left as they are:** the macOS-host-only `hw/display/apple-gfx*.m`
  (upstream's, plus the RFC v7 changes above). They are not built on Linux.

The KVM host commits on top of steelbrain's branch (the history; some are
superseded as described above):

- `vmapple: run macOS guests with KVM on Asahi Linux hosts` (Anees Iqbal):
  KVM wiring, Apple's private PAuth HVC service, PSCI 1.1, Linux `map_pages`.
- `hw/vmapple/bdif`: report the real root/aux disk sizes (not a fixed 64 GiB).
- `target/arm/kvm`: return the VMApple PAC HVC status in x0 (macOS 26).
- `hw/display/reims-vgpu-mmio`: poll the device without a host window (headless).
- `hw/vmapple`: follow upstream's removal of `machines-qom.h`.
- `hw/vmapple`: the `avp,rtc` real-time clock (machine property `avp-rtc`).
- `hw/vmapple`: `gfx-device=none` for guests without a paravirtual GPU.
- `hw/display/reims-vgpu-mmio`: packed page views on Linux (memfd-backed RAM).
- `util`: guest RAM aligned to the host's THP PMD size (32 MiB on 16K hosts).
- `virtio-balloon`: `macos-units` for Apple's AppleVirtIOBalloon driver.
- `virtio-snd`: answer empty JACK_INFO/CHMAP_INFO queries (AppleVirtIOSound).
- `hw/vmapple`: at most `max-instances` (default 2, the macOS licence limit)
  vmapple guests per Linux host; a further QEMU refuses to start.
- `virtio`: relocate a used ring that macOS 26's AppleVirtIO driver places
  inside the available ring (`x-fix-overlapping-used`, on for vmapple); fixes
  ~8 % of boots never reaching the network and ~4 % with no sound device.

- `virtio-pci`: `x-ascending-capabilities` (default off) links a device's
  PCI capability list in address order, keeping each capability's offset and
  contents. macOS 27 guests are reported to need it on every virtio device;
  turn it on for all of them with
  `-global virtio-pci.x-ascending-capabilities=on`. Tested here: macOS 26
  boots and runs with it on; macOS 27 itself is untested.

- `hw/display/apv-gpu-proxy`: offer the backend `/dev/udmabuf` (property
  `udmabuf`, default off; never with a balloon), so its GPU imports guest
  RAM as dma-bufs. Every page the GPU touches stays pinned while the guest
  runs, which in practice is all of guest RAM.

- `hw/display`: `apv-gpu-proxy`, the out-of-process GPU device, replacing the
  in-process Reims shims; vmapple's `gfx-device` takes `apple-gfx-mmio`,
  `apv-gpu-proxy` or `none`.

It needs a host kernel with two KVM patches: Apple's PAuth VM-key state and
in-KVM emulation of MMIO loads/stores without a syndrome (`patches/` in the
experiment repository below). Usage, tests and the technical notes are in
aquarat/apple-macos-arm64-vm-guest.

## Contributing

This fork is maintained first of all for its maintainer's own machines and
published as open source so that anyone, upstream projects included, can use
or adopt the changes under their licences. Contributions are welcome: bug
reports, results from other machines, and pull requests, including work done
with AI coding assistants or agents. Please review and test what you submit,
say in the pull request what you tested it on, and mention the AI tool if you
used one. [AGENTS.md](AGENTS.md) is this fork's guide for agents and people.
QEMU itself does not accept AI-generated code
(`docs/devel/code-provenance.rst`), and nothing from this fork is submitted
there.

Asahi Linux does not accept generative-AI material in contributions, because
of its clean-room reverse-engineering requirements
([policy](https://asahilinux.org/llm-policy/)). If you contribute to Asahi,
read that policy before you read the code here.

## Taking upstream changes

```sh
git remote add upstream https://gitlab.com/qemu-project/qemu.git
git remote add steelbrain https://github.com/steelbrain/qemu-reims-vgpu.git
git fetch upstream master && git fetch steelbrain host-reims-vgpu-vmapple
git merge steelbrain/host-reims-vgpu-vmapple
git merge upstream/master
```

Keep this fork's `AGENTS.md` (`git checkout --ours AGENTS.md` on a conflict),
and do not take back `.github/workflows/lockdown.yml`: upstream's mirror
workflow closes every pull request opened on GitHub.

steelbrain's branch carries the in-process Reims shims this fork removed; if a
merge brings any back (`hw/display/reims-vgpu-*`, the cargo glue in
`hw/display/meson.build`), drop them again.
Do not take d235e51310's vendor capability in `hw/vmapple/virtio-blk.c` (the
`PCI_CAP_ID_VNDR` with "transport encryption disabled") or its own relinking
there; this fork's `x-ascending-capabilities` covers the order.

Then build (`MODE=oop scripts/build-qemu.sh` in the experiment repository)
and run the Ventura/Tahoe job loops before pushing.
