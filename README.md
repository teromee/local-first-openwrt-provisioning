# Build the firmware locally. Make the controller optional.

![Concept art of a small wired network](cover.jpg)

*An OpenWrt provisioning case study for home networks and small deployments.*

If I already know what a router will do, why flash generic firmware and repeat the same configuration by hand? I wanted a local tool that turns a device model, role and package list into a reviewable image. I also wanted the convenience of a controller for several APs without making it mandatory for a household with one router.

**Status:** A local builder/dashboard was prototyped and its pre-flash review iterated. Enrollment and automatic backhaul below are design proposals. No validated hardware matrix, measured failover or production controller is claimed.

```mermaid
flowchart LR
 A[Model, hardware revision, role, packages] --> B[Local Image Builder]
 P[Official target archive and pinned feeds] --> B
 B --> R[Review image type, packages and hash]
 R --> F[Operator flashes a supported device]
 F --> Q{First-boot choice}
 Q --> L[Standalone configuration]
 Q --> J[Verify controller identity and opt in]
 J --> C[Controller applies desired settings]
 L --> D[Device forwards traffic locally]
 J --> D
```

## Two tools, one contract

The builder makes an artifact and exits. The controller manages an opted-in device after installation. Neither belongs in the forwarding path. A versioned manifest connects the build receipt to the device’s reported capabilities.

Pin the OpenWrt release, hardware revision, target profile, package set and image type. Use the matching official Image Builder; cache packages by release, architecture and verified digest. The review should expose inputs that can change between builds, including feed metadata, package versions, overlays, and builder identity. A digest identifies the output, not its hardware compatibility or reproducibility. Wrong-target builds and unverifiable package inputs should fail visibly.

| Role | Upstream path | What to prove |
| --- | --- | --- |
| Wired AP | Ethernet | Local bridge; routing and DHCP stay with the gateway |
| Mesh-capable AP | Prefer Ethernet; compatible wireless fallback | Check upstream reachability, use hysteresis, and keep one forwarding path active to avoid loops |
| Wi-Fi repeater | Existing Wi-Fi | Document routed or supported Layer 2 mode; do not promise a transparent bridge to arbitrary APs |

Backhaul is the AP’s path upstream; roaming is the client’s decision to change APs. Two wired APs may support roaming without being a wireless mesh.

At first boot, generate a device identity. The operator verifies the controller and grants scoped, short-lived enrollment; discovery is only a hint. Do not embed credentials in images or build logs. Stage changes that can cut management access and revert unless confirmed. The device should continue forwarding with its last known good configuration if the optional controller is offline.

## Prove one device before broadening support

1. Generate a pinned wired-AP image for one hardware revision. Inspect the manifest, image type and digest; reject a wrong-target request before flashing.
2. Verify the supported device boots, obtains or serves addressing as intended, and can be recovered device-locally.
3. Enroll a second unit, turn off the controller, and verify traffic and local administration continue. Stage an intentionally bad management setting and verify rollback.
4. Later, test Ethernet removal, upstream loss with carrier still up, unstable links, and return to Ethernet. Record packet loss and recovery time rather than labeling the design seamless.

[OpenWrt Image Builder](https://openwrt.org/docs/guide-user/additional-software/imagebuilder) · [Wireless modes and options](https://openwrt.org/docs/guide-user/network/wifi/basic)
