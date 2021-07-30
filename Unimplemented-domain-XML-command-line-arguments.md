### Last synced with libvirt release: **7.6.0**

This is a list of libvirt `<domain>` XML configuration knobs that are not yet exposed on the virt-install/virt-xml command line. Implementing any of these options is a good introductory task for getting involved in the virt-manager project. See the [wiki home page](https://github.com/virt-manager/virt-manager/wiki) for a link to a patch tutorial for implementing one of these options.

### Extensions to existing command line options

* `--cputune` ([libvirt cputune docs](https://libvirt.org/formatdomain.html#elementsCPUTuning))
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
  * `--cputune iothreadsched[0-9]*.priority`: `<iothreadsched scheduler=X/>`
  * `--cputune emulatorsched.iothreads`: `<emulatorsched iothreads=X/>`
  * `--cputune emulatorsched.scheduler`: `<emulatorsched scheduler=X/>`
  * `--cputune emulatorsched.priority`: `<emulatorsched priority=X/>`
  * `--cputune cachetune[0-9]*.monitor[0-9]*.level`: `<cachetune><monitor level=X/>`
  * `--cputune cachetune[0-9]*.monitor[0-9]*.vcpus`: `<cachetune><monitor vcpus=X/>`

* `--numatune`: ([libvirt numatune docs](https://libvirt.org/formatdomain.html#elementsNUMATuning))
  * `--numatune memory.placement=`: `<numatune><memory placement=X/>`
  * `--numatune memnode[0-9]*.cellid=`: `<numatune><memnode cellid=X/>`
  * `--numatune memnode[0-9]*.mode=`: `<numatune><memnode mode=X/>`
  * `--numatune memnode[0-9]*.nodeset=`: `<numatune><memnode nodeset=X/>`

* `--cpu`: ([libvirt cpu docs](https://libvirt.org/formatdomain.html#elementsCPU))
  * `--cpu check`: `<cpu check=X>`
  * `--cpu model.fallback`: `<model fallback=X/>`
  * `--cpu model.vendor_id`: `<model vendor_id=X/>`
  * `--cpu numa.cell[0-9]*.memAccess`: `<cell memAccess=X>`
  * `--cpu numa.cell[0-9]*.discard`: `<cell discard=X>`
  * `--cpu numa.cell[0-9]*.cache.level`: `<cell><cache level=X>`
  * `--cpu numa.cell[0-9]*.cache.associativity`: `<cell><cache associativity=X>`
  * `--cpu numa.cell[0-9]*.cache.policy`: `<cell><cache policy=X>`
  * `--cpu numa.cell[0-9]*.cache.size.value`: `<cell><cache><size value=X>`
  * `--cpu numa.cell[0-9]*.cache.size.unit`: `<cell><cache><size unit=X>`
  * `--cpu numa.cell[0-9]*.cache.line.value`: `<cell><cache><size value=X>`
  * `--cpu numa.cell[0-9]*.cache.line.unit`: `<cell><cache><size unit=X>`
  * `--cpu numa.interconnects.latency[0-9]*.initiator`: `<numa><interconnects><latency initiator=X>`
  * `--cpu numa.interconnects.latency[0-9]*.target`: `<numa><interconnects><latency target=X>`
  * `--cpu numa.interconnects.latency[0-9]*.cache`: `<numa><interconnects><latency cache=X>`
  * `--cpu numa.interconnects.latency[0-9]*.type`: `<numa><interconnects><latency type=X>`
  * `--cpu numa.interconnects.latency[0-9]*.value`: `<numa><interconnects><latency value=X>`
  * `--cpu numa.interconnects.latency[0-9]*.unit`: `<numa><interconnects><latency unit=X>`
  * `--cpu numa.interconnects.bandwidth[0-9]*` with same latency subvalues
  * `--cpu topology.dies=X`: `<topology dies=X>`
  * `--cpu migrateable=on|off`: `<cpu migrateable=X>`

* `--features`: ([libvirt features docs](https://libvirt.org/formatdomain.html#elementsFeatures))
  * `--features hyperv.vpindex.state=on|off`: `<hyperv><vpindex state=on|off/>`
  * `--features hyperv.vpindex.runtime=on|off`: `<hyperv><vpindex runtime=on|off/>`
  * `--features hyperv.vendor_id.state=on|off`: `<hyperv><vendor_id state=on|off/>`
  * `--features hyperv.vendor_id.value=X`: `<hyperv><vendor_id value=X/>`
  * `--features hyperv.frequencies=on|off`: `<hyperv><frequencies runtime=on|off/>`
  * `--features hyperv.reenlightenment.state=on|off`: `<hyperv><reenlightenment state=on|off/>`
  * `--features hyperv.tlbflush.state=on|off`: `<hyperv><tlbflush state=on|off/>`
  * `--features hyperv.ipi.runtime=on|off`: `<hyperv><ipi runtime=on|off/>`
  * `--features hyperv.evmcs.state=on|off`: `<hyperv><evmcs state=on|off/>`
  * `--features hyperv.stimer.state=on|off`: `<hyperv><stimer state=on|off/>`
  * `--features hyperv.stimer.direct.state=on|off`: `<hyperv><stimer><direct state=on|off/>`
  * `--features msrs.unknown=X`: `<msrs unknown=X/>`
  * `--features ioapic.driver=X`: `<ioapic driver=X/>`
  * `--features htm.state=X`: `<htm state=X/>`
  * `--features hpt.resizing=X`: `<hpt resizing=X/>`
  * `--features hpt.maxpagesize=X`: `<hpt><maxpaesize>X`
  * `--features hpt.maxpagesize.unit=X`: `<hpt><maxpagesize unit=X>`
  * `--features smm.tseg=X`: `<smm><tseg>X`
  * `--features smm.tseg.unit=X`: `<smm><tseg unit=X>`
  * `--features nested-hv.state=X`: `<nested-hv state=X/>`
  * `--features ccf-assist.state=X`: `<ccf-assist state=X/>`
  * `--features xen.e820_host.state=X`: `<xen><e820_host state=X>`
  * `--features cfpc.value=X`: `<cfpc value=X>`
  * `--features sbbc.value=X`: `<sbbc value=X>`
  * `--features ibs.value=X`: `<ibs value=X>`
  * `--features xen.passthrough.mode=X`: `<xen><passthrough mode=X>`

* `--clock`: ([libvirt clock docs](https://libvirt.org/formatdomain.html#elementsTime))
  * `--clock timezone=X`: `<clock timezone=X>`
  * `--clock adjustment=X`: `<clock adjustment=X>`
  * `--clock basis=X`: `<clock basis=X>`

* `--disk`: ([libvirt disk docs](https://libvirt.org/formatdomain.html#elementsDisks))
  * `--disk model=X`: `<disk model=X>`
  * `--disk source.tls=on|off`: `<source tls=yes|no>`
  * `--disk source.mode=X`: `<source mode=X>`
  * `--disk source.host[0-9]*.
  * `--disk source.snapshot.name=X`: `<source><snapshot name=X/>`
  * `--disk source.config.file=X`: `<source><config file=X/>`
  * `--disk source.reconnect.enabled=yes|no`: `<source><reconnect enabled=X/>
  * `--disk source.reconnect.timeout=int`: `<source><reconnect timeout=X/>`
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
  * `--disk source.query=X`: `<disk><source query=X>`
  * `--disk source.cookies.cookie[0-9]*.name=X`: `<disk><source><cookies><cookie name=X>`
  * `--disk source.cookies.cookie[0-9]*.name=X`: `<disk><source><cookies><cookie name=X>`
  * `--disk source.ssl.verify=X`: `<disk><source><ssl verify=yes|no>`
  * `--disk source.slices.slice[0-9]*.type=X`: `<disk><source><slices><slice type=X>`
  * `--disk source.slices.slice[0-9]*.offset=X`: `<disk><source><slices><slice offset=X>`
  * `--disk source.slices.slice[0-9]*.size=X`: `<disk><source><slices><slice size=X>`
  * `--disk source.initiator.ign.name=X`: `<disk><source><initiator><iqn name=X>`
  * `--disk source.identity.user=X`: `<disk><source><identity user=X>`
  * `--disk source.identity.group=X`: `<disk><source><identity group=X>`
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
  * `--disk driver.metadata_cache.max_size=X`: `<disk><driver><metadata_cache><max_size>X`
  * `--disk backenddomain.name=X`: `<disk><backenddomain name=X/>`
  * `--disk product=X`: `<disk><product>X`
  * `--disk vendor=X`: `<disk><vendor>X`


* `--controller`: ([libvirt controller docs](https://libvirt.org/formatdomain.html#elementsControllers))
  * `--controller master.startport=X`: `<controller><master startport=X/>`
  * `--controller ports=`: `<controller ports=X/>`
  * `--controller vectors=`: `<controller vectors=X/>`
  * `--controller driver.cmd_per_lun=`: `<controller><driver cmd_per_lun=X/>`
  * `--controller driver.ioeventfd=`: `<controller><driver ioeventfd=X/>`
  * `--controller driver.max_sectors=`: `<controller><driver max_sectors=X/>`
  * `--controller model.name=`: `<controller><model name=X/>`
  * `--controller maxEventChannels=`: `<controller maxEventChannels=X>`


* ip/route configuration: ([libvirt ip configuration docs](https://libvirt.org/formatdomain.html#ipconfig))
  * `ip[0-9]*.address=X`: `<ip address=X/>`
  * `ip[0-9]*.family=X`: `<ip family=X/>`
  * `ip[0-9]*.peer=X`: `<ip peer=X/>`
  * `ip[0-9]*.prefix=X`: `<ip prefix=X/>`
  * `route[0-9]*.address=X`: `<route address=X/>`
  * `route[0-9]*.family=X`: `<route family=X/>`
  * `route[0-9]*.gateway=X`: `<route gateway=X/>`
  * `route[0-9]*.netmask=X`: `<route netmask=X/>`
  * `route[0-9]*.prefix=X`: `<route prefix=X/>`

* `--hostdev`: ([libvirt hostdev docs](https://libvirt.org/formatdomain.html#elementsHostDev))
  * `--hostdev display=on|off`: `<hostdev display=X>`
  * `--hostdev ramfb=on|off`: `<hostdev ramfb=X>`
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
  * `--hostdev source.auth.username=X`: `<hostdev><source><auth username=X>`
  * `--hostdev source.auth.secret.type=X`: `<hostdev><source><auth><secret type=X>`
  * `--hostdev source.auth.secret.usage=X`: `<hostdev><source><auth><secret usage=X>`
  * `--hostdev source.initiator.iqn.name=X`: `<hostdev><source><initiator><iqn name=X>`
  * `--hostdev source.product.id=X`: `<hostdev><source><product id=X/>`
  * `--hostdev source.vendor.id=X`: `<hostdev><source><vendor id=X/>`
  * `--hostdev source.writeFiltering=yes|no`: `<hostdev><source writeFiltering=yes|no>`
  * `--hostdev teaming.type=`: `<hostdev><teaming type=X>`
  * `--hostdev teaming.persistent=`: `<hostdev><teaming persistent=X>`
  * ip configuration options. for both <hostdev> and <hostdev><source> possibly

* `--interface`/`--network`: ([libvirt interface docs](https://libvirt.org/formatdomain.html#elementsNICS))
  * all hostdev subsys properties: managed, sgio, rawio, etc.
  * ip configuration options. for both <interface> and <interface><source> possibly
  * `--interface backend.tap=`: `<interface><backend tap=X/>`
  * `--interface backend.vhost=`: `<interface><backend vhost=X/>`
  * `--interface backenddomain.name=`: `<interface><backenddomain name=X/>`
  * `--interface bandwidth.inbound.average=X`: `<interface><bandwidth><inbound average=X/>`
  * `--interface bandwidth.inbound.peak=X`: `<interface><bandwidth><inbound peak=X/>`
  * `--interface bandwidth.inbound.burst=X`: `<interface><bandwidth><inbound burst=X/>`
  * `--interface bandwidth.inbound.floor=X`: `<interface><bandwidth><inbound floor=X/>`
  * `--interface bandwidth.outbound.average=X`: `<interface><bandwidth><outbound average=X/>`
  * `--interface bandwidth.outbound.peak=X`: `<interface><bandwidth><outbound peak=X/>`
  * `--interface bandwidth.outbound.burst=X`: `<interface><bandwidth><outbound burst=X/>`
  * `--interface coalesce.rx.frames.max=`: `<coalesce><rx><frames max=X/>`
  * `--interface driver.event_idx=X`: `<interface><driver event_idx=X/>`
  * `--interface driver.ioeventfd=X`: `<interface><driver ioeventfd=X/>`
  * `--interface driver.name=X`: `<interface><driver name=X/>`
  * `--interface driver.queues=X`: `<interface><driver queues=X/>`
  * `--interface driver.rxmode=X`: `<interface><driver rxmode=X/>`
  * `--interface driver.rx_queue_size=X`: `<interface><driver rx_queue_size=X/>`
  * `--interface driver.txmode=X`: `<interface><driver txmode=X/>`
  * `--interface driver.tx_queue_size=X`: `<interface><driver tx_queue_size=X/>`
  * `--interface driver.host.csum=X`: `<interface><driver><host csum=X/>`
  * `--interface driver.host.gso=X`: `<interface><driver><host gso=X/>`
  * `--interface driver.host.tso4=X`: `<interface><driver><host tso4=X/>`
  * `--interface driver.host.tso6=X`: `<interface><driver><host tso6=X/>`
  * `--interface driver.host.ecn=X`: `<interface><driver><host ecn=X/>`
  * `--interface driver.host.ufo=X`: `<interface><driver><host ufo=X/>`
  * `--interface driver.host.mrg_rxbuf=X`: `<interface><driver><host mrg_rxbuf=X/>`
  * `--interface driver.guest.csum=X`: `<interface><driver><guest csum=X/>`
  * `--interface driver.guest.tso4=X`: `<interface><driver><guest tso4=X/>`
  * `--interface driver.guest.tso6=X`: `<interface><driver><guest tso6=X/>`
  * `--interface driver.guest.ecn=X`: `<interface><driver><guest ecn=X/>`
  * `--interface driver.guest.ufo=X`: `<interface><driver><guest ufo=X/>`
  * `--interface filterref.parameter[0-9]*.name=X`: <interface><filterref><parameter name=X/>`
  * `--interface filterref.parameter[0-9]*.value=X`: <interface><filterref><parameter value=X/>`
  * `--interface guest.dev=X`: `<interface><guest dev=X/>`
  * `--interface rom.enabled=on|off`: `<interface><rom enabled=X/>`
  * `--interface script.path=`: `<interface><script path=X/>`
  * `--interface downscript.path=`: `<interface><downscript path=X/>`
  * `--interface mac.static=`: `<interface><mac static=X>`
  * `--interface source.address=`: `<interface><source address=X/>`
  * `--interface source.bridge=`: `<interface><source bridge=X/>`
  * `--interface source.dev=`: `<interface><source dev=X/>`
  * `--interface source.network=`: `<interface><source network=X/>`
  * `--interface source.port=`: `<interface><source port=X/>`
  * `--interface source.local.address=`: `<interface><local address=X/>`
  * `--interface source.local.port=`: `<interface><local port=X/>`
  * `--interface source.reconnect.enabled=yes|no`: `<interface><source><reconnect enabled=X/>`
  * `--interface source.reconnect.timeout=X`: `<interface><source><reconnect timeout=X/>`
  * `--interface target.managed=yes|no`: `<interface><target managed=X>`
  * `--interface tune.sndbuf=`: `<interface><tune><sndbuf>X`
  * `--interface vlan.trunk`: `<interface><vlan trunk=X/>`
  * `--interface vlan.tag[0-9]".id`: `<interface><vlan><tag id=X/>`
  * `--interface vlan.tag[0-9]".nativeMode`: `<interface><vlan><tag nativeMode=X/>`
  * `--interface teaming.type=`: `<interface><teaming type=X>`
  * `--interface teaming.persistent=`: `<interface><teaming persistent=X>`
  * `--interface port.isolated=yes|no`: `<interface><port isolated=yes|no>`
  * `--interface acpi.index=4`: `<interface><acpi index=X/>`

* `--graphics`: ([libvirt graphics docs](https://libvirt.org/formatdomain.html#elementsGraphics))
  * `--graphics autoport=on|off`: `<graphics autoport=X>`
  * `--graphics connected=X`: `<graphics connected=X>`
  * `--graphics display=X`: `<graphics display=X>`
  * `--graphics fullscreen=on|off`: `<graphics fullscreen=X>`
  * `--graphics multiUser=on|off`: `<graphics multiUser=X>`
  * `--graphics replaceUser=on|off`: `<graphics replaceUser=X>`
  * `--graphics sharePolicy=X`: `<graphics sharePolicy=X>`
  * `--graphics websocket=X`: `<graphics websocket=X>`
  * `--graphics xauth=X`: `<graphics xauth=X>`
  * `--graphics channel[0-9]*.name=X`: `<graphics><channel name=X/>`
  * `--graphics channel[0-9]*.mode=X`: `<graphics><channel mode=X/>`
  * `--graphics jpeg.compression=X`: `<graphics><jpeg compression=X/>`
  * `--graphics playback.compression=X`: `<graphics><playback compression=X/>`
  * `--graphics powerControl=yes|no`: `<graphics powerControl=X/>`
  * `--graphics audio.id=7`: `<graphics><audio id=X/>`

* `--video`: ([libvirt video docs](https://libvirt.org/formatdomain.html#elementsVideo))
  * `--video driver.name=X`: `<video><driver name=X/>`
  * `--video driver.vgaconf=X`: `<video><driver vgaconf=X/>`
  * `--video model.acceleration.accel2d=on|off`: `<video><model><acceleration accel2d=X/>`
  * `--video model.acceleration.rendernode=`: `<video><model><acceleration rendernode=X/>`
  * `--video model.primary=on|off`: `<video><model primary=X/>`
  * `--video model.resolution.x=`: `<video><model><resolution x=>`
  * `--video model.resolution.y=`: `<video><model><resolution y=>`


### New command line options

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

* `--audio`: ([libvirt audio docs](https://libvirt.org/formatdomain.html#audio-devices))
  * `--audio type=X`: `<audio type=X>`
  * `--audio id=X`: `<audio id=X>`
  * `--audio timerPeriod=int`: `<audio timerPeriod=X/>`
  * `--audio tryMMap=yes|no`: `<audio tryMMap=X/>`
  * `--audio exclusive=yes|no`: `<audio exclusive=X/>`
  * `--audio dspPolicy=str`: `<audio dspPolicy=X/>`
  * `--audio serverName=str`: `<audio serverName=X/>`
  * `--audio driver=str`: `<audio driver=X/>`
  * `--audio path=str`: `<audio path=X/>`
  * `--audio input.dev=X`: `<audio><input dev=X>`
  * `--audio input.bufferCount=int`: `<audio><input bufferCount=X>`
  * `--audio input.serverName=str`: `<audio><input serverName=X>`
  * `--audio input.clientName=str`: `<audio><input clientName=X>`
  * `--audio input.connectPorts=str`: `<audio><input connectPorts=X>`
  * `--audio input.tryPoll=str`: `<audio><input tryPoll=X>`
  * `--audio input.exactName=str`: `<audio><input exactName=X>`
  * `--audio input.name=str`: `<audio><input name=X>`
  * `--audio input.streamName=str`: `<audio><input streamName=X>`
  * `--audio input.latency=int`: `<audio><input latency=X>`
  * `--audio input.mixingEngine=str`: `<audio><input mixingEngine=X>`
  * `--audio input.fixedSettings=str`: `<audio><input fixedSettings=X>`
  * `--audio input.voices=int`: `<audio><input voices=X>`
  * `--audio input.bufferLength=int`: `<audio><input bufferLength=X>`
  * `--audio input.settings.frequency=int`: `<audio><input><settings frequency=X>`
  * `--audio input.settings.channels=int`: `<audio><input><settings channels=X>`
  * `--audio input.settings.format=str`: `<audio><input><settings format=X>`
  * All `--audio input.X` properties are possible with `--audio output.X` as well

### Command line options that are up to date
  * `--boot` ([libvirt boot/os docs](https://libvirt.org/formatdomain.html#elementsOS))
  * `--input`: ([libvirt input docs](https://libvirt.org/formatdomain.html#elementsInput))
  * `--shmem`: ([libvirt shmem docs](https://libvirt.org/formatdomain.html#elementsShmem))
  * `--memdev`: ([libvirt memory device docs](https://libvirt.org/formatdomain.html#elementsMemory))
  * `--events`: ([libvirt events docs](https://libvirt.org/formatdomain.html#elementsEvents))
  * `--memtune`: ([libvirt memtune docs](https://libvirt.org/formatdomain.html#elementsMemoryTuning))
  * `--resource`: ([libvirt resource docs](https://libvirt.org/formatdomain.html#resPartition))
  * `--pm`: ([libvirt powermanagement docs](https://libvirt.org/formatdomain.html#elementsPowerManagement))
  * `--security`: ([libvirt seclabel docs](https://libvirt.org/formatdomain.html#seclabel))
  * `--sound`: ([libvirt sound docs](https://libvirt.org/formatdomain.html#elementsSound))
  * `--watchdog`: ([libvirt watchdog docs](https://libvirt.org/formatdomain.html#elementsWatchdog))
  * `--panic`: ([libvirt panic docs](https://libvirt.org/formatdomain.html#elementsPanic))
  * `--tpm`: ([libvirt tpm docs](https://libvirt.org/formatdomain.html#elementsTpm))
  * `--filesystem`: ([libvirt filesystem docs](https://libvirt.org/formatdomain.html#elementsFilesystems))
  * `--vsock`: ([libvirt vsock docs](https://libvirt.org/formatdomain.html#vsock)
  * `--smartcard`: ([libvirt smartcard docs](https://libvirt.org/formatdomain.html#elementsSmartcard))
  * `--rng`: ([libvirt rng docs](https://libvirt.org/formatdomain.html#elementsRng))
  * `--iommu`: ([libvirt iommu docs](https://libvirt.org/formatdomain.html#elementsIommu))
  * `--sysinfo` ([libvirt sysinfo docs](https://libvirt.org/formatdomain.html#elementsSysinfo))
  * `--metadata` ([libvirt metadata docs](https://libvirt.org/formatdomain.html#elementsMetadata))
  * `--vcpus` ([libvirt vcpus docs](https://libvirt.org/formatdomain.html#elementsCPUAllocation))
  * `--memorybacking`: ([libvirt memorybacking docs](https://libvirt.org/formatdomain.html#elementsMemoryBacking))
  * `--iothreads`: ([libvirt iothread docs](https://libvirt.org/formatdomain.html#elementsIOThreadsAllocation))
  * `--blkiotune`: ([libvirt blkiotune docs](https://libvirt.org/formatdomain.html#elementsBlockTuning))
  * `--keywrap`: ([libvirt keywrap docs](https://libvirt.org/formatdomain.html#keywrap)]
  * `--memballoon`: ([libvirt memballoon docs](https://libvirt.org/formatdomain.html#elementsMemBalloon))
  * `--launchsecurity`: ([libvirt launchSecurity docs](https://libvirt.org/formatdomain.html#sev))
  * char devices: (--channel, --serial, --parallel, --console, --rng, --redirdev, --smartcard): ([libvirt char docs](https://libvirt.org/formatdomain.html#elementsConsole)
  * shared device virtio options ([libvirt virtio options docs](https://libvirt.org/formatdomain.html#elementsVirtio))
  * shared device address options ([libvirt address docs](https://libvirt.org/formatdomain.html#elementsAddress))