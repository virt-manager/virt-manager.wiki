**This list is a work in progress and not yet complete**

### Extensions to existing command line options

* `--metadata` ([libvirt metadata docs](https://libvirt.org/formatdomain.html#elementsMetadata))
  * `--metadata genid`: `<domain><genid>` element

* `--boot` ([libvirt boot docs](https://libvirt.org/formatdomain.html#elementsOS))
  * `--boot firmware`: `<os firmware=X>`
  * `--boot bootloader_args`: `<domain><bootloader_args>`
  * `--boot acpi.table`: `<os><acpi><table>`
  * `--boot acpi.table.type`: `<os><acpi><table type=X>`
  * `--boot initenv`: `<os><initenv>`
    * This may require special handling, like `--boot initargs`
  * `--boot initdir`: `<os><initdir>`
  * `--boot inituser`: `<os><inituser>`
  * `--boot initgroup`: `<os><initgroup>`

* `--sysinfo` ([libvirt sysinfo docs](https://libvirt.org/formatdomain.html#elementsSysinfo))
  * `--sysinfo oemStrings.entry`: `<oemStrings><entry>X</entry>`
    * This may require some special handling
  * `--sysinfo chassis.asset`: `<chassis><entry name='asset'>X</entry>`
  * `--sysinfo chassis.manufacturer`: `<chassis><entry name='manufacturer'>X</entry>`
  * `--sysinfo chassis.serial`: `<chassis><entry name='serial'>X</entry>`
  * `--sysinfo chassis.sku`: `<chassis><entry name='sku'>X</entry>`
  * `--sysinfo chassis.version`: `<chassis><entry name='version'>X</entry>`

* `--vcpus` ([libvirt vcpus docs](https://libvirt.org/formatdomain.html#elementsCPUAllocation))
  * `--vcpus current`: `<vcpu current=X>`
  * `--vcpus vcpu[0-9]*.id`: `<vcpus><vcpu id=X>`
  * `--vcpus vcpu[0-9]*.enabled`: `<vcpus><vcpu enabled=yes|no>`
  * `--vcpus vcpu[0-9]*.hotpluggable`: `<vcpus><vcpu hotpluggable=yes|no>`
  * `--vcpus vcpu[0-9]*.order`: `<vcpus><vcpu order=X>`

* `--cputune` ([libvirt cputune docs](https://libvirt.org/formatdomain.html#elementsCPUTuning))
  * `--cputune emulatorpin.cpuset`: `<emulatorpin cpuset=X/>`
  * `--cputune iothreadpin[0-9]*.iothread`: `<iothreadpin iothread=X/>`
  * `--cputune iothreadpin[0-9]*.cpuset`: `<iothreadpin cpuset=X/>`
  * `--cputune shares`: `<shares>X</shares>`
  * `--cputune quota`: `<quota>X</quota>`
  * `--cputune global_period`: `<global_period>X</global_period>`
  * `--cputune global_quota`: `<global_quota>X</global_quota>`
  * `--cputune emulator_period`: `<emulator_period>X</emulator_period>`
  * `--cputune emulator_quota`: `<emulator_quota>X</emulator_quota>`
  * `--cputune iothread_period`: `<iothread_period>X</iothread_period>`
  * `--cputune iothread_quota`: `<iothread_quota>X</iothread_quota>`
  * `--cputune vcpusched[0-9]*.vcpus`: `<vcpusched vcpus=X/>`
  * `--cputune vcpusched[0-9]*.scheduler`: `<vcpusched scheduler=X/>`
  * `--cputune vcpusched[0-9]*.priority`: `<vcpusched priority=X/>`
  * `--cputune iothreadsched[0-9]*.iothreads`: `<iothreadsched iothreads=X/>`
  * `--cputune iothreadsched[0-9]*.scheduler`: `<iothreadsched scheduler=X/>`
  * `--cputune cachetune[0-9]*.vcpus`: `<cachetune vcpus=X>`
  * `--cputune cachetune[0-9]*.cache[0-9]*.id`: `<cachetune><cache id=X/>`
  * `--cputune cachetune[0-9]*.cache[0-9]*.level`: `<cachetune><cache leve=X/>`
  * `--cputune cachetune[0-9]*.cache[0-9]*.type`: `<cachetune><cache type=X/>`
  * `--cputune cachetune[0-9]*.cache[0-9]*.size`: `<cachetune><cache size=X/>`
  * `--cputune cachetune[0-9]*.cache[0-9]*.unit`: `<cachetune><cache unit=X/>`
  * `--cputune cachetune[0-9]*.monitor[0-9]*.level`: `<cachetune><monitor level=X/>`
  * `--cputune cachetune[0-9]*.monitor[0-9]*.vcpus`: `<cachetune><monitor vcpus=X/>`
  * `--cputune memorytune[0-9]*.vcpus`: `<memorytune vcpus=X>`
  * `--cputune memorytune[0-9]*.node[0-9]*.id`: `<memorytune><node id=X/>`
  * `--cputune memorytune[0-9]*.node[0-9]*.bandwidth`: `<memorytune><node bandwidth=X/>`

* `--memtune`: ([libvirt memtune docs](https://libvirt.org/formatdomain.html#elementsMemoryTuning))
  * `--memtune hard_limit.unit=`: `<hard_limit unit=X/>`
  * `--memtune soft_limit.unit=`: `<soft_limit unit=X/>`
  * `--memtune swap_hard_limit.unit=`: `<swap_hard_limit unit=X/>`
  * `--memtune min_guarantee.unit=`: `<min_guarantee unit=X/>`

* `--numatune`: ([libvirt numatune docs](https://libvirt.org/formatdomain.html#elementsNUMATuning))
  * `--numatune memory.placement=`: `<numatune><memory placement=X/>`
  * `--numatune memnode[0-9]*.cellid=`: `<numatune><memnode cellid=X/>`
  * `--numatune memnode[0-9]*.mode=`: `<numatune><memnode mode=X/>`
  * `--numatune memnode[0-9]*.nodeset=`: `<numatune><memnode nodeset=X/>`

* `--blkiotune`: ([libvirt blkiotune docs](https://libvirt.org/formatdomain.html#elementsBlockTuning))
  * `--blkiotune device[0-9]*.read_bytes_sec`: `<device><read_bytes_sec>X`
  * `--blkiotune device[0-9]*.write_bytes_sec`: `<device><write_bytes_sec>X`
  * `--blkiotune device[0-9]*.read_iops_sec`: `<device><read_iops_sec>X`
  * `--blkiotune device[0-9]*.write_iops_sec`: `<device><write_iops_sec>X`

* `--cpu`: ([libvirt cpu docs](https://libvirt.org/formatdomain.html#elementsCPU))
  * `--cpu check`: `<cpu check=X>`
  * `--cpu model.fallback`: `<model fallback=X/>`
  * `--cpu model.vendor_id`: `<model vendor_id=X/>`
  * `--cpu topology.sockets`: `<topology sockets=X/>`
  * `--cpu topology.cores`: `<topology cores=X/>`
  * `--cpu topology.threads`: `<topology threads=X/>`
  * `--cpu cell[0-9]*.memAccess`: <cell memAccess=X>`
  * `--cpu cell[0-9]*.discard`: <cell discard=X>`

* `--features`: ([libvirt features docs](https://libvirt.org/formatdomain.html#elementsFeatures))
  * `--features hyperv.vpindex=on|off`: `<hyperv><vpindex state=on|off/>`
  * `--features hyperv.runtime=on|off`: `<hyperv><vpindex runtime=on|off/>`
  * `--features hyperv.vendor_id=on|off`: `<hyperv><vendor_id state=on|off/>`
  * `--features hyperv.vendor_id.value=X`: `<hyperv><vendor_id value=X/>`
  * `--features hyperv.frequencies=on|off`: `<hyperv><frequencies runtime=on|off/>`
  * `--features hyperv.reenlightenment=on|off`: `<hyperv><reenlightenment state=on|off/>`
  * `--features hyperv.tlbflush=on|off`: `<hyperv><tlbflush state=on|off/>`
  * `--features hyperv.ipi=on|off`: `<hyperv><ipi runtime=on|off/>`
  * `--features hyperv.evmcs=on|off`: `<hyperv><evmcs state=on|off/>`
  * `--features msrs.unknown=X`: `<msrs unknown=X/>`
  * `--features ioapic.driver=X`: `<ioapic driver=X/>`
  * `--features htm=X`: `<htm state=X/>`
  * `--features hpt.resizing=X`: `<hpt resizing=X/>`
  * `--features hpt.maxpagesize=X`: `<hpt><maxpaesize>X`
  * `--features hpt.maxpagesize.unit=X`: `<hpt><maxpagesize unix=X>`
  * `--features smm.tseg=X`: `<smm><tseg>X`
  * `--features smm.tseg.unit=X`: `<smm><tseg unit=X>`
  * `--features nested-hv=X`: `<nested-hv state=X/>`

* `--clock`: ([libvirt clock docs](https://libvirt.org/formatdomain.html#elementsTime))
  * `--clock timezone=X`: `<clock timezone=X>`
  * `--clock adjustment=X`: `<clock adjustment=X>`
  * `--clock basis=X`: `<clock basis=X>`
  * Fine grained time config


### New command line options
* `--iothreads`: ([libvirt iothread docs](https://libvirt.org/formatdomain.html#elementsIOThreadsAllocation))
  * `--iothreads iothreads=`: `<domain><iothreads>X</iothreads>`
  * `--iothreads iothreadids.iothreads[0-9]*.id`: `<domain><iothreadids><iothread id=X>` attribute

* `--memorybacking`: ([libvirt memorybacking docs](https://libvirt.org/formatdomain.html#elementsMemoryBacking))
  * `--memorybacking hugepages=on|off`: `<hugepages/>`
  * `--memorybacking hugepages.page[0-9]*.size`: `<hugepages><page size=X/>`
  * `--memorybacking hugepages.page[0-9]*.unit`: `<hugepages><page unit=X/>`
  * `--memorybacking hugepages.page[0-9]*.nodeset`: `<hugepages><page nodeset=X/>`
  * `--memorybacking nosharepages=on|off`: `<nosharepages/>`
  * `--memorybacking locked=on|off`: `<locked/>`
  * `--memorybacking discard=on|off`: `<discard/>`
  * `--memorybacking source.type=`: `<source type=X>`
  * `--memorybacking access.mode=`: `<access mode=X>`
  * `--memorybacking allocation.mode=`: `<allocation mode=X>`


### Command line options that are up to date
  * `--events`: ([libvirt events docs](https://libvirt.org/formatdomain.html#elementsEvents))
  * `--resource`: ([libvirt resource docs](https://libvirt.org/formatdomain.html#resPartition))
  * `--pm`: ([libvirt powermanagement docs](https://libvirt.org/formatdomain.html#elementsPowerManagement))