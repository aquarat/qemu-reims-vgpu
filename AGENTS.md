# AGENTS.md: aquarat/qemu-reims-vgpu

How AI agents (and people) work in this fork. It replaces upstream QEMU's
`AGENTS.md`, which governs contributions to QEMU itself; see "Upstream QEMU's
policy" below.

## What this repository is

QEMU for running macOS guests under KVM on Apple Silicon hosts running Asahi
Linux, with the Reims paravirtual GPU in a separate process
(`apv-gpu-proxy`). `master` is upstream QEMU, plus steelbrain's VMApple/Reims
branch, plus this fork's own commits; [README.asahi-kvm.md](README.asahi-kvm.md)
describes the layers, the GPU device, the code from other authors and how
upstream changes are taken.

It is maintained first of all for its maintainer's own machines. It is
published as open source so that anyone, upstream projects included, can use
or adopt the changes under their licences. Nothing is submitted upstream from
here.

## AI-assisted work is welcome

Agents may write anything here: features, fixes, refactors, tests and
documentation. Most of this fork's own commits were written with an AI coding
assistant. What is asked of every change, however it was written:

- whoever submits it has read it, understands it and can explain it;
- it was built and tested (see "Testing"), and the commit or pull request says
  what was run;
- AI involvement is disclosed with a commit trailer, as in the history:
  `Co-Authored-By: <assistant or model> <noreply address>`.

## Upstream QEMU's policy

QEMU does not accept AI-generated content in contributions to QEMU
(`docs/devel/code-provenance.rst`). That policy applies to patches sent to
QEMU, not to work in this fork. Consequences:

- Do not send this fork's AI-assisted changes to qemu-devel or QEMU's GitLab,
  and do not prepare them as upstream submissions. Anyone who wants a change
  in QEMU has to bring it there under QEMU's own rules.
- Keep `docs/devel/code-provenance.rst` and the rest of QEMU's documentation
  as upstream has them.
- Asahi Linux does not accept generative-AI material either, because of its
  clean-room reverse-engineering requirements
  ([policy](https://asahilinux.org/llm-policy/)). The README points Asahi
  contributors to it.

## Where changes go

- This fork's work is in `hw/vmapple/`, `target/arm/kvm-vmapple.c`,
  `hw/display/apv-gpu-proxy*`, `include/hw/display/apv-gpu-proxy-protocol.h`
  (MIT, shared with the backend) and small, contained changes to QEMU devices
  (`hw/virtio/`, `util/`). Keep changes to upstream files small and
  self-contained so that upstream merges stay easy.
- `target/arm/hvf/` and `hw/display/apple-gfx*.m` stay as upstream has them.
- The in-process Reims device is gone for good: do not bring back
  `hw/display/reims-vgpu-*` or its cargo glue. Do not take d235e51310's
  vendor capability in `hw/vmapple/virtio-blk.c`
  (README.asahi-kvm.md, "Taking upstream changes").
- When a change adds or changes a property, a protocol message or a
  behaviour a user sees, update README.asahi-kvm.md in the same commit or
  series.
- Code taken from someone else keeps its authorship and licence, and gets a
  line in README.asahi-kvm.md, "Code from other authors".

## Commits

- One logical change per commit. The subject is `subsystem: what changed`, as
  in QEMU; the body says why and, for a fix, what was observed.
- New files carry an SPDX licence line: GPL-2.0-or-later like QEMU, unless
  the file is shared with another project (the protocol header is MIT).
- This repository is public: no host names, IP addresses, personal paths or
  e-mail addresses other than GitHub noreply addresses, no secrets, and no
  Apple firmware, disk images or data taken from Apple's files.

## Testing

- Build the out-of-process configuration with `MODE=oop scripts/build-qemu.sh`
  in [aquarat/apple-macos-arm64-vm-guest](https://github.com/aquarat/apple-macos-arm64-vm-guest),
  and run its macOS guest job loops (Ventura and Tahoe) before pushing a
  change that touches guest-visible behaviour. Run QEMU's own tests for the
  code you changed where it has them.
- A guest boot is not enough for a change to a device's guest interface: run
  the workload that exercised the problem, and say how many runs passed.

## Security

- A bug in upstream QEMU code that can break guest isolation goes to QEMU's
  confidential process (https://www.qemu.org/contribute/security-process/),
  not to a public issue. `docs/system/security.rst` says what QEMU treats as
  a vulnerability: bugs reachable from a guest under KVM on a
  virtualization-focused machine, not every crash or assertion.
- A bug in this fork's own code (`apv-gpu-proxy`, the vmapple KVM wiring)
  that a guest or the GPU backend can use to escape: open an issue here that
  names the component and the impact, without an exploit, and say a private
  channel is wanted.
- The GPU backend runs as a separate process: treat everything it sends over
  the proxy socket as untrusted input, as guest input is.
