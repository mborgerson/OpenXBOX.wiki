```
memory
0000000000000000-0000000fffffffff (prio 0, RW): system
  0000000000000000-0000000003ffffff (prio 0, RW): xbox.ram
  0000000004000000-00000000ffffffff (prio 0, RW): alias pci-hole @pci 0000000004000000-00000000ffffffff
  00000000fee00000-00000000feefffff (prio 4096, RW): icc-apic-container
    00000000fee00000-00000000feefffff (prio 0, RW): apic-msi
I/O
0000000000000000-000000000000ffff (prio 0, RW): io
  0000000000000000-0000000000000fff (prio 1, RW): alias pci_bridge_io @pci_bridge_io 0000000000000000-0000000000000fff
  0000000000000020-0000000000000021 (prio 0, RW): pic
  0000000000000040-0000000000000043 (prio 0, RW): pit
  0000000000000061-0000000000000061 (prio 0, RW): elcr
  0000000000000070-0000000000000073 (prio 0, RW): rtc
  000000000000007e-000000000000007f (prio 0, RW): kvmvapic
  00000000000000a0-00000000000000a1 (prio 0, RW): pic
  0000000000000170-0000000000000177 (prio 0, RW): ide
  00000000000001f0-00000000000001f7 (prio 0, RW): ide
  0000000000000376-0000000000000376 (prio 0, RW): ide
  00000000000003f6-00000000000003f6 (prio 0, RW): ide
  00000000000004d0-00000000000004d0 (prio 0, RW): elcr
  00000000000004d1-00000000000004d1 (prio 0, RW): elcr
  0000000000000cf8-0000000000000cfb (prio 0, RW): pci-conf-idx
  0000000000000cfc-0000000000000cff stdout: xbox-lpc
xbox-smbus
xbox-agp
0000000000000000-0000000fffffffff (prio 0, RW): alias bus master @system 0000000000000000-0000000fffffffff
piix3-ide
0000000000000000-0000000fffffffff (prio 0, RW): alias bus master @system 0000000000000000-0000000fffffffff
pci-ohci
0000000000000000-0000000fffffffff (prio 0, RW): alias bus master @system 0000000000000000-0000000fffffffff
pci-ohci
0000000000000000-0000000fffffffff (prio 0, RW): alias bus master @system 0000000000000000-0000000fffffffff
nvnet
0000000000000000-0000000fffffffff (prio 0, RW): alias bus master @system 0000000000000000-0000000fffffffff
mcpx-apu
0000000000000000-0000000fffffffff (prio 0, RW): alias bus master @system 0000000000000000-0000000fffffffff
mcpx-aci
0000000000000000-0000000fffffffff (prio 0, RW): alias bus master @system 0000000000000000-0000000fffffffff
nv2a
0000000000000000-0000000fffffffff (prio 0, RW): alias bus master @system 0000000000000000-0000000fffffffff
aliases
pci
0000000000000000-7ffffffffffffffe (prio 0, RW): pci
  00000000f0000000-00000000f3ffffff (prio 1, RW): alias pci_bridge_pref_mem @pci_bridge_pci 00000000f0000000-00000000f3ffffff
  00000000fd000000-00000000fe7fffff (prio 1, RW): alias pci_bridge_mem @pci_bridge_pci 00000000fd000000-00000000fe7fffff
  00000000fe800000-00000000fe87ffff (prio 1, RW): mcpx-apu-mmio
    00000000fe820000-00000000fe82ffff (prio 0, RW): mcpx-apu-vp
    00000000fe830000-00000000fe83ffff (prio 0, RW): mcpx-apu-gp
    00000000fe850000-00000000fe85ffff (prio 0, RW): mcpx-apu-ep
  00000000fec00000-00000000fec00fff (prio 1, RW): mcpx-aci-mmio
    00000000fec00000-00000000fec000ff (prio 0, RW): mcpx-aci-nam
    00000000fec00100-00000000fec0017f (prio 0, RW): mcpx-aci-nabm
  00000000fed00000-00000000fed000ff (prio 1, RW): ohci
  00000000fed08000-00000000fed080ff (prio 1, RW): ohci
  00000000fef00: 0000000000000000-0000000fffffffff (prio 0, RW): system
  0000000000000000-0000000003ffffff (prio 0, RW): xbox.ram
  0000000004000000-00000000ffffffff (prio 0, RW): alias pci-hole @pci 0000000004000000-00000000ffffffff
  00000000fee00000-00000000feefffff (prio 4096, RW): icc-apic-container
    00000000fee00000-00000000feefffff (prio 0, RW): apic-msi
pci_bridge_pci
0000000000000000-7ffffffffffffffe (prio 0, RW): pci_bridge_pci
  00000000f0000000-00000000f3ffffff (prio 1, RW): alias nv2a-vram-pci @xbox.ram 0000000000000000-0000000003ffffff
  00000000fd000000-00000000fdffffff (prio 1, RW): nv2a-mmio
    00000000fd000000-00000000fd000fff (prio 0, RW): PMC
    00000000fd001000-00000000fd001fff (prio 0, RW): PBUS
    00000000fd002000-00000000fd003fff (prio 0, RW): PFIFO
    00000000fd007000-00000000fd007fff (prio 0, RW): PRMA
    00000000fd008000-00000000fd008fff (prio 0, RW): PVIDEO
    00000000fd009000-00000000fd009fff (prio 0, RW): PTIMER
    00000000fd00a000-00000000fd00afff (prio 0, RW): PCOUNTER
    00000000fd00b000-00000000fd00bfff (prio 0, RW): PVPE
    00000000fd00d000-00000000fd00dfff (prio 0, RW): PTV
    00000000fd0a0000-00000000fd0bffff (prio 0, RW): PRMFB
    00000000fd0c0000-00000000fd0c0fff (prio 0, RW): PRMVIO
    00000000fd100000-00000000fd100fff (prio 0, RW): PFB
    00000000fd101000-00000000fd101fff (prio 0, RW): PSTRAPS
    00000000fd400000-00000000fd401fff (prio 0, RW): PGRAPH
    00000000fd600000-00000000fd600fff (prio 0, RW): PCRTC
    00000000fd601000-00000000fd601fff (prio 0, RW): PRMCIO
    00000000fd680000-00000000fd680fff (prio 0, RW): PRAMDAC
    00000000fd681000-00000000fd681fff (prio 0, RW): PRMDIO
    00000000fd700000-00000000fd7fffff (prio 0, RW): nv2a-ramin
    00000000fd800000-00000000fdffffff (prio 0, RW): USER
xbox.bios
0000000000000000-00000000000fffff (prio 0, R-): xbox.bios
xbox.ram
0000000000000000-0000000003ffffff (prio 0, RW): xbox.ram
```