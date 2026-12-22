# Motherbox — Modular Edge Computing Platform

Formerly Raspberry Pi NAS Filesystem, Motherbox is a modular, single-computer edge platform for ASTRO. The eventual homelab remains ASTRO’s central system; Motherbox provides local storage, networking, monitoring and, with upgraded compute hardware, accelerated edge AI.

## Design evolution

| Stage | Scope | Status |
| --- | --- | --- |
| Original concept | Custom raw NAND storage device paired with Raspberry Pi | Superseded |
| Rev A | Raspberry Pi NAS with custom 90 × 90 mm USB-to-NVMe carrier, JMS583 bridge and M.2 2280 SSD target | Historical design |
| Rev B | Raspberry Pi NAS with conventional SATA SSD storage and USB adapter, revised printed enclosure and mounting system | Historical design |
| Rev C — Motherbox | Motherboard-independent, modular edge computing enclosure | In development |

The original raw NAND approach was abandoned to reduce controller and firmware complexity. Rev A adopted standard NVMe storage with a custom bridge PCB. Rev B shifted to conventional SSDs and a commercial adapter to simplify implementation. Rev C expands the scope beyond storage: NAS functionality becomes one service of a general-purpose edge device.

## Rev C design direction

- One enclosure and one primary computer: Raspberry Pi 4B initially, with a future NVIDIA Jetson Orin Nano Super upgrade.
- New CAD assembly rather than modifying the legacy enclosure; target main enclosure envelope 170 × 170 × 130 mm.
- Load-bearing removable panels with interlocking joints; no independent endoskeleton.
- Interchangeable compute mounting interfaces and rear I/O inserts; retain recessed, board-specific locating features on replaceable parts.
- Independent enclosure cooling, front telemetry display and common DC power architecture.
- Redesigned modular SSD cage; the Rev B folder holder will not carry forward.
- Evaluate powered USB storage expansion and an internal Ethernet switch as needed.
- Preserve local infrastructure services while enabling accelerated speech, vision and other edge workloads after the compute upgrade. The central homelab remains the primary ASTRO system.

Component clearances, joint strength, airflow, power budget, drive count and exact mounting dimensions remain to be validated. Rev C is not yet a completed or tested design.

## Historical CAD

- [Rev A mechanical archive](hardware/mechanical/rev-a/)
- [Rev B mechanical archive](hardware/mechanical/rev-b/)

Rev B preserves the enclosure, lid, mounting plate, folder holder, mounting folder assembly, mounting tab, USB-C adapter reference and separate adapter holder as historical design artifacts. The assembly is retained alongside its constituent parts rather than replacing them.

### Third-party CAD attribution

`Folder_for_Usb_C_adapter.step` incorporates geometry from [Folder Drive](https://www.thingiverse.com/thing:7144839) by [Jodinsky_lab](https://www.thingiverse.com/Jodinsky_lab/designs), licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). Justin Nwajei did not create the original holder. The source mesh was converted to STEP for CAD integration and is also incorporated into `Mounting_Folder.step`. The third-party geometry remains subject to its noncommercial license; no separate ownership or license is claimed for it.

## Historical NVMe carrier electronics

The custom carrier was designed around a 90 × 90 mm, four-layer PCB, a JMicron JMS583 USB-to-PCIe bridge and a standard M.2 2280 NVMe SSD (originally targeting 4 TB). The KiCad schematic and supporting artifacts remain archived; the schematic was reviewed and passed ERC, but PCB layout, fabrication and physical validation were not completed. The carrier is no longer a prerequisite for Motherbox.

- [PCB archive](hardware/pcb/)
- [Schematic review](hardware/pcb/schematic_review.md)
- [Bill of materials](hardware/pcb/BOM.md)

## Planned services

- Local file sharing (SMB/NFS), storage health and capacity monitoring.
- CPU, memory, temperature, network and transfer telemetry on a local status interface.
- ASTRO edge integration, with workload placement determined by the installed compute board and the central homelab.

These services are design objectives, not claims of completed integration.

## Author

Justin Nwajei
