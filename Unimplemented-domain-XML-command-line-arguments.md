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
  * Fine grained timer config

* shared device options:
  *  device virtio options ([libvirt virtio options docs](https://libvirt.org/formatdomain.html#elementsVirtio))
    * `driver.iommu=on|off`: `<driver iommu=on|off>`
    * `driver.ats=on|off`: `<driver ats=on|off>`
  * device boot options
    * `boot.loadparm=`: `<boot loadparm=X/>` (<disk> and <interface> only)
  * device alias options
    * `alias.name=`: `<alias name=X/>`
  * device address options ([libvirt address docs](https://libvirt.org/formatdomain.html#elementsAddress))
    * `address.zpic.uid=`: `<address><zpci uid=x/>`
    * `address.zpic.fid=`: `<address><zpci fid=x/>`

* `--disk`: ([libvirt disk docs](https://libvirt.org/formatdomain.html#elementsDisks))
  * `--disk rawio=on|off`: `<disk rawio=>`
  * `--disk source.tls=on|off`: `<source tls=yes|no>`
  * `--disk source.mode=X`: `<source mode=X>`
  * `--disk source.host[0-9]*.
  * `--disk source.snapshot.name=X`: `<source><snapshot name=X/>`
  * `--disk source.config.file=X`: `<source><config file=X/>`
  * `--disk auth.username=X`: `<disk><auth username=X>`
  * `--disk source.auth.secret.type=X`: `<disk><source><auth><secret type=X>`
  * `--disk source.auth.secret.usage=X`: `<disk><source><auth><secret usage=X>`
  * `--disk source.auth.secret.uuid=X`: `<disk><source><auth><secret uuid=X>`
  * `--disk source.encryption.format=X`: `<disk><source><encryption format=X>`
  * `--disk source.encryption.secret.type=X`: `<disk><source><encryption><secret type=X>`
  * `--disk source.encryption.secret.usage=X`: `<disk><source><encryption><secret usage=X>`
  * `--disk source.encryption.secret.uuid=X`: `<disk><source><encryption><secret uuid=X>`
  * `--disk source.encryption.cipher.name=X`: `<disk><source><encryption><cipher name=X>`
  * `--disk source.encryption.cipher.size=X`: `<disk><source><encryption><cipher size=X>`
  * `--disk source.encryption.cipher.mode=X`: `<disk><source><encryption><cipher mode=X>`
  * `--disk source.encryption.cipher.hash=X`: `<disk><source><encryption><cipher hash=X>`
  * `--disk source.encryption.ivgen.name=X`: `<disk><source><encryption><ivgen name=X>`
  * `--disk source.encryption.ivgen.hash=X`: `<disk><source><encryption><ivgen hash=X>`
  * `--disk source.initiator.ign.name=X`: `<disk><source><initiator><iqn name=X>`
  * `--disk target.tray=`: `<disk><target tray=>`
  * `--disk iotune.total_bytes_sec=X`: `<disk><iotune><total_bytes_sec>X`
  * `--disk iotune.read_bytes_sec=X`: `<disk><iotune><read_bytes_sec>X`
  * `--disk iotune.write_bytes_sec=X`: `<disk><iotune><write_bytes_sec>X`
  * `--disk iotune.total_iops_sec=X`: `<disk><iotune><total_iops_sec>X`
  * `--disk iotune.read_iops_sec=X`: `<disk><iotune><read_iops_sec>X`
  * `--disk iotune.write_iops_sec=X`: `<disk><iotune><write_iops_sec>X`
  * `--disk iotune.total_bytes_sec_max=X`: `<disk><iotune><total_bytes_sec_max>X`
  * `--disk iotune.read_bytes_sec_max=X`: `<disk><iotune><read_bytes_sec_max>X`
  * `--disk iotune.write_bytes_sec_max=X`: `<disk><iotune><write_bytes_sec_max>X`
  * `--disk iotune.total_iops_sec_max=X`: `<disk><iotune><total_iops_sec_max>X`
  * `--disk iotune.read_iops_sec_max=X`: `<disk><iotune><read_iops_sec_max>X`
  * `--disk iotune.write_iops_sec_max=X`: `<disk><iotune><write_iops_sec_max>X`
  * `--disk iotune.size_iops_sec=X`: `<disk><iotune><size_iops_sec>X`
  * `--disk iotune.group_name=X`: `<disk><iotune><group_name>X`
  * `--disk iotune.total_bytes_sec_max_length=X`: `<disk><iotune><total_bytes_sec_max_length>X`
  * `--disk iotune.read_bytes_sec_max_length=X`: `<disk><iotune><read_bytes_sec_max_length>X`
  * `--disk iotune.write_bytes_sec_max=X`: `<disk><iotune><write_bytes_sec_max>X`
  * `--disk iotune.total_iops_sec_max_length=X`: `<disk><iotune><total_iops_sec_max_length>X`
  * `--disk iotune.read_iops_sec_max_length=X`: `<disk><iotune><read_iops_sec_max_length>X`
  * `--disk iotune.write_iops_sec_max=X`: `<disk><iotune><write_iops_sec_max>X`
  * `--disk driver.rerror_policy=X`: `<disk><driver rerror_policy=X>`
  * `--disk driver.ioeventfd=X`: `<disk><driver ioeventfd=X>`
  * `--disk driver.event_idx=X`: `<disk><driver event_idx=X>`
  * `--disk driver.iothread=X`: `<disk><driver iothread=X>`
  * `--disk driver.queues=X`: `<disk><driver queues=X>`
  * `--disk backenddomain.name=X`: `<disk><backenddomain name=X/>`
  * `--disk wwn=X`: `<disk><wwn>X`
  * `--disk product=X`: `<disk><product>X`
  * `--disk vendor=X`: `<disk><vendor>X`

* `--filesystem`: ([libvirt filesystem docs](https://libvirt.org/formatdomain.html#elementsFilesystems))
  * `--filesystem driver.iommu=on|off`: `<filesystem><driver iommu=on|off>`
  * `--filesystem driver.ats=on|off`: `<filesystem><driver ats=on|off>`
  * `--filesystem driver.name=X`: `<filesystem><driver name=X>`
  * `--filesystem driver.type=X`: `<filesystem><driver type=X>`
  * `--filesystem driver.wrpolicy=X`: `<filesystem><driver wrpolicy=X>`
  * `--filesystem readonly=on|off`: `<filesystem><readonly/>`
  * `--filesystem source.usage=X`: `<filesystem><source usage=X>`
  * `--filesystem space_soft_limit=X`: <filesystem><space_soft_limit>X`
  * `--filesystem space_hard_limit=X`: <filesystem><space_hard_limit>X`

* `--controller`: ([libvirt controller docs](https://libvirt.org/formatdomain.html#elementsControllers))
  * `--controller master.startport=X`: `<controller><master startport=X/>`
  * `--controller ports=`: `<controller ports=X/>`
  * `--controller vectors=`: `<controller vectors=X/>`
  * `--controller driver.cmd_per_lun=`: `<controller><driver cmd_per_lun=X/>`
  * `--controller driver.iothread=`: `<controller><driver iothread=X/>`
  * `--controller driver.ioeventfd=`: `<controller><driver ioeventfd=X/>`
  * `--controller driver.max_sectors=`: `<controller><driver max_sectors=X/>`
  * `--controller model.name=`: `<controller><model name=X/>`
  * `--controller target.busNr=`: `<controller><target busNr=X/>`
  * `--controller target.chassis=`: `<controller><target chassis=X/>`
  * `--controller target.chassisNr=`: `<controller><target chassisNr=X/>`
  * `--controller target.index=`: `<controller><target index=X/>`
  * `--controller target.node=`: `<controller><target node=X/>`
  * `--controller target.port=`: `<controller><target port=X/>`

* `--hostdev`: ([libvirt hostdev docs](https://libvirt.org/formatdomain.html#elementsHostDev))
  * `--hostdev display=`: `<hostdev display=X>`
  * `--hostdev managed=`: `<hostdev managed=X>`
  * `--hostdev mode=`: `<hostdev mode=X>`
  * `--hostdev model=`: `<hostdev model=X>`
  * `--hostdev rawio=on|off`: `<hostdev rawio=X>`
  * `--hostdev readonly=on|off`: `<hostdev><readonly/>`
  * `--hostdev sgio=on|off`: `<hostdev sgio=X>`
  * `--hostdev shareable=on|off`: `<hostdev><shareable/>`
  * `--hostdev rom.file=`: `<hostdev><rom file=X/>`
  * `--hostdev rom.enabled=on|off`: `<hostdev><rom enabled=X/>`
  * `--hostdev source.block=X`: `<hostdev><source><block>X`
  * `--hostdev source.char=X`: `<hostdev><source><char>X`
  * `--hostdev source.interface=X`: `<hostdev><source><interface>X`
  * `--hostdev source.name=X`: `<hostdev><source name=X/>`
  * `--hostdev source.protocol=X`: `<hostdev><source protocol=X/>`
  * `--hostdev source.startupPolicy=X`: `<hostdev><source startupPolicy=X/>`
  * `--hostdev source.wwpn=X`: `<hostdev><source wwpn=X/>`
  * `--hostdev source.adapter.name=X`: `<hostdev><source><adapter name=X/>`
  * `--hostdev source.address.bus=X`: `<hostdev><source><address bus=X/>`
  * `--hostdev source.address.device=X`: `<hostdev><source><address device=X/>`
  * `--hostdev source.address.domain=X`: `<hostdev><source><address domain=X/>`
  * `--hostdev source.address.function=X`: `<hostdev><source><address function=X/>`
  * `--hostdev source.address.slot=X`: `<hostdev><source><address slot=X/>`
  * `--hostdev source.address.target=X`: `<hostdev><source><address target=X/>`
  * `--hostdev source.address.unit=X`: `<hostdev><source><address unit=X/>`
  * `--hostdev source.address.uuid=X`: `<hostdev><source><address uuid=X/>`
  * `--hostdev source.host.name=X`: `<hostdev><source><host name=X/>`
  * `--hostdev source.host.port=X`: `<hostdev><source><host port=X/>`
  * `--hostdev source.ip[0-9]*.address=X`: <hostdev><source><ip address=X/>`
  * `--hostdev source.ip[0-9]*.family=X`: <hostdev><source><ip family=X/>`
  * `--hostdev source.ip[0-9]*.peer=X`: <hostdev><source><ip peer=X/>`
  * `--hostdev source.ip[0-9]*.prefix=X`: <hostdev><source><ip prefix=X/>`
  * `--hostdev source.route[0-9]*.address=X`: <hostdev><source><route address=X/>`
  * `--hostdev source.route[0-9]*.family=X`: <hostdev><source><route family=X/>`
  * `--hostdev source.route[0-9]*.gateway=X`: <hostdev><source><route gateway=X/>`
  * `--hostdev source.route[0-9]*.netmask=X`: <hostdev><source><route netmask=X/>`
  * `--hostdev source.route[0-9]*.prefix=X`: <hostdev><source><route prefix=X/>`
  * `--hostdev source.product.id=X`: `<hostdev><source><product id=X/>`
  * `--hostdev source.vendor.id=X`: `<hostdev><source><vendor id=X/>`

* char source options (----channel, --serial, --parallel, --console, --rng, --redirdev): ([libvirt char docs](https://libvirt.org/formatdomain.html#elementsConsole)
  * `log.append=yes|no`: `<log append=X/>`
  * `log.file=X`: `<log file=X/>`
  * `protocol.type=X`: `<protocol type=X/>`
  * `source[0-9]*.append=on|off`: `<source append=X/>`
  * `source[0-9]*.channel=X`: `<source channel=X/>`
  * `source[0-9]*.host=X`: `<source host=X/>`
  * `source[0-9]*.master=X`: `<source master=X/>`
  * `source[0-9]*.mode=X`: `<source mode=X/>`
  * `source[0-9]*.path=X`: `<source path=X/>`
  * `source[0-9]*.service=X`: `<source service=X/>`
  * `source[0-9]*.slave=X`: `<source slave=X/>`
  * `source[0-9]*.tls=yes|no`: `<source tls=X/>`
  * `source[0-9]*.reconnect.enabled=yes|no`: `<source><reconnect enabled=X/>`
  * `source[0-9]*.reconnect.timeout=X`: `<source><reconnect timeout=X/>`
  * `source[0-9]*.seclabel.*`: `<source><seclabel>` config

* `--redirdev`: ([libvirt redirdev docs](https://libvirt.org/formatdomain.html#elementsRedir))
  * char source properties listed above

* `--smartcard`: ([libvirt smartcard docs](https://libvirt.org/formatdomain.html#elementsSmartcard))
  * char source propeties listed above
  * `--smartcard certificate[0-9]*=`: `<smartcard><certificate>X`
  * `--smartcard database=`: `<smartcard><database>X`

* `--interface`: ([libvirt interface docs](https://libvirt.org/formatdomain.html#elementsNICS))
  * `--interface rom.enabled=on|off`: `<interface><rom enabled=X/>`
  * XXX

* `--input`: ([libvirt input docs](https://libvirt.org/formatdomain.html#elementsInput))
  * `--input model=X`: `<input model=X/>`
  * `--input source.evdev=X`: `<input><source evdev=X/>`

* `--graphics`: ([libvirt graphics docs](https://libvirt.org/formatdomain.html#elementsGraphics))
  * XXX

* `--video`: ([libvirt video docs](https://libvirt.org/formatdomain.html#elementsVideo))
  * `--video driver.vgaconf=X`: `<video><driver vgaconf=X/>`
  * `--video model.acceleration.accel2d=on|off`: `<video><model><acceleration accel2d=X/>`
  * `--video model.primary=on|off`: `<video><model primary=X/>`
  * virtio device options

* char devices: `--serial`, `--parallel`, `--console`, `--channel`: ([libvirt char docs](https://libvirt.org/formatdomain.html#elementsConsole))
  * char source options listed above
  * XXX

* `--memballoon`: ([libvirt memballoon docs](https://libvirt.org/formatdomain.html#elementsMemBalloon))
  * `--memballoon autodeflate=on|off`: `<memballoon autodeflate=X/>`
  * `--memballoon stats.period=X`: `<memballoon><stats period=X/>`
  * virtio device options

* `--rng`: ([libvirt rng docs](https://libvirt.org/formatdomain.html#elementsRng))
  * char source options above
  * virtio device options

* `--memdev`: ([libvirt memory device docs](https://libvirt.org/formatdomain.html#elementsMemory))
  * `--memdev discard=on|off`: `<memory discard=X>`
  * `--memdev source.alignsize=X`: `<memory><source><alignsize>X`
  * `--memdev source.pmem=on|off`: `<memory><source><pmem/>`
  * `--memdev target.readonly=on|off`: `<memory><target><readonly/>`

* `--vsock`: ([libvirt vsock docs](https://libvirt.org/formatdomain.html#vsock)
  * `--vsock cid.address=`: `<vsock><cid address=X/>`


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

* `--keywrap`: ([libvirt keywrap docs](https://libvirt.org/formatdomain.html#keywrap)]
  * `--keywrap cipher[0-9]*.name=`: `<keywrap><cipher name=X/>`
  * `--keywrap cipher[0-9]*.state=on|off`: `<keywrap><cipher state=X/>`

* `--launchsecurity`: ([libvirt launchSecurity docs](https://libvirt.org/formatdomain.html#sev))
  * `--launchsecurity type=`: `<launchSecurity type=X>`
  * `--launchsecurity policy=`: `<launchSecurity><policy>X`
  * `--launchsecurity cbitpos=`: `<launchSecurity><cbitpos>X`
  * `--launchsecurity reducedPhysBits=`: `<launchSecurity><reducedPhysBits>X`
  * `--launchsecurity dhCert=`: `<launchSecurity><dhCert>X`
  * `--launchsecurity session=`: `<launchSecurity><session>X`

* `--lease`: ([libvirt lease docs](https://libvirt.org/formatdomain.html#elementsLease)]
  * `--lease lockspace=`: `<lease><lockspace>X`
  * `--lease key=`: `<lease><key>X`
  * `--lease target.path=`: `<lease><target path=X/>`
  * `--lease target.offset=`: `<lease><target offset=X/>`

* `--redirfilter`: ([libvirt redirfilter docs](https://libvirt.org/formatdomain.html#elementsRedir)]
  * `--redirfilter usbdev[0-9]*.allow=yes|no`: `<redirfilter><usbdev allow=X/>`
  * `--redirfilter usbdev[0-9]*.class=`: `<redirfilter><usbdev class=X/>`
  * `--redirfilter usbdev[0-9]*.product=`: `<redirfilter><usbdev product=X/>`
  * `--redirfilter usbdev[0-9]*.vendor=`: `<redirfilter><usbdev vendor=X/>`
  * `--redirfilter usbdev[0-9]*.version=`: `<redirfilter><usbdev version=X/>`

* `--hub` : ([libvirt hub docs](https://libvirt.org/formatdomain.html#elementsHub)]
  * `--hub type=X`: `<hub type=X/>`
  * common device options

* `--nvram`: ([libvirt nvram docs](https://libvirt.org/formatdomain.html#elementsNVRAM))
  * device address options

* `--iommu`: ([libvirt iommu docs](https://libvirt.org/formatdomain.html#elementsIommu))
  * `--iommu model=`: `<iommu model=X/>`
  * `--iommu driver.intremap=on|off`: `<iommu><driver intremap=X/>`
  * `--iommu driver.caching_mode=on|off`: `<iommu><driver caching_mode=X/>`
  * `--iommu driver.eim=on|off`: `<iommu><driver eim=X/>`
  * `--iommu driver.iotlb=on|off`: `<iommu><driver iotlb=X/>`

* `--shmem`: ([libvirt shmem docs](https://libvirt.org/formatdomain.html#elementsShmem))
  * `--shmem name`: `<shmem name=X>`
  * `--shmem size`: `<shmem><size>X`
  * `--shmem model.type`: `<shmem><model type=X>`
  * `--shmem msi.ioeventfd=on|off`: `<shmem><msi ioeventfd=X/>`
  * `--shmem msi.vectors`: `<shmem><msi vectors=X/>`
  * `--shmem server.path`: `<shmem><server path=X/>`

### Command line options that are up to date
  * `--events`: ([libvirt events docs](https://libvirt.org/formatdomain.html#elementsEvents))
  * `--resource`: ([libvirt resource docs](https://libvirt.org/formatdomain.html#resPartition))
  * `--pm`: ([libvirt powermanagement docs](https://libvirt.org/formatdomain.html#elementsPowerManagement))
  * `--security`: ([libvirt seclabel docs](https://libvirt.org/formatdomain.html#seclabel))
  * `--sound`: ([libvirt sound docs](https://libvirt.org/formatdomain.html#elementsSound))
  * `--watchdog`: ([libvirt watchdog docs])(https://libvirt.org/formatdomain.html#elementsWatchdog))
  * `--panic`: ([libvirt panic docs](https://libvirt.org/formatdomain.html#elementsPanic))
  * `--tpm`: ([libvirt tpm docs](https://libvirt.org/formatdomain.html#elementsTpm))