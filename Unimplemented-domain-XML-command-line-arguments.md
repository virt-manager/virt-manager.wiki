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


### New command line options
* `--iothreads`: ([libvirt iothread docs](https://libvirt.org/formatdomain.html#elementsIOThreadsAllocation))
  * `--iothreads iothreads=`: `<domain><iothreads>X</iothreads>`
  * `--iothreads iothreadids.iothreads[0-9]*.id`: `<domain><iothreadids><iothread id=X>` attribute