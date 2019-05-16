virt-manager ships with a tool called virt-xml, which enables editing libvirt XML from the command line in one shot. This page will walk through an example of patching virt-xml to support a new libvirt XML value. All this code is shared with virt-install as well, so both tools benefit.

A bit of background: libvirt VM configuration is in XML format. It has [quite an extensive XML schema](http://libvirt.org/formatdomain.html). For QEMU/KVM guests, most of the XML attributes map to qemu command line values. QEMU is always adding new emulated hardware and new features, which in turn require the XML schema to be extended. For example, [this libvirt commit](https://github.com/libvirt/libvirt/commit/08d07e5fd8a4c072bf040b3949bbd969f98d1081) allows disabling SPICE graphics drag and drop support by adding `<filetransfer enable='no/>` to `<domain><devices><graphics>`.

For this example patch, we are going to expose a similar, but fake, property: `<filetransfer FAKEVIRTMANAGER='FOO'/>`, also part of the `<graphics>` device.

We are using a fake example here because when extending virt-xml/virt-install we actually don't need to care much about how the underlying feature works. The job of these tools is largely just to build and process the XML correctly. 
It is the job of libvirt and qemu to make sure the feature actually works.

XXX You can see the completed virt-xml git commit over here.
XXX link contributing guidelines.
XXX link to final commit


## Step 1: Run the test suite

Run the test suite with:

```sh
./setup.py test
```

If you aren't running with latest libvirt, you may see test skips here or even failures. It is helpful to report test suite failures to the mailing list, but it's not required. For the sake of your patch, the main thing to check is that your changes do not cause any additional or different failures.


## Step 2: XML generation

Starting with virt-manager git, first we extend the internal API to map a python class property to its associated XML value.

The virtinst/ directory contains the internal XML building API used by all the tools shipped with virt-manager. There's generally a single file and class per XML object, for example

* virtinst/devices/graphics.py: <domain><devices><graphics>
* virtinst/devices/disk.py: <domain><devices><disk>
* virtinst/domain/cpu.py: <domain><cpu>
* virtinst/domain/os.py: <domain><os>
* etc.

If you aren't sure what file or class you need to alter, try grepping for a property you know that virt-install already supports. So, for example, using virt-install --graphics=? I see that there's a property named passwdValidTo. Doing 'git grep passwdValidTo' will point to virtinst/device/graphics.py. Command line names don't always map to internal names but it's a starting point.

'XMLProperty' is some custom glue that maps a python class property to an XML value, for both reading and writing. The value passed to XMLProperty is an XML xpath string, which is used to identify a location in an XML document. For our needs the main cases you need to know are:

* To set <foo><bar>X</bar></foo>, use XMLProperty("./foo/bar")
* To set <foo bar=X/>, use XMLProperty("./foo/@bar")

The latter case is the patter we want, so we add `zlip_compression = XMLProperty("./zlib/@compression"). The full change is:



```diff
diff --git a/virtinst/devices/graphics.py b/virtinst/devices/graphics.py
index c0a28dd6..7b3c1e6b 100644
--- a/virtinst/devices/graphics.py
+++ b/virtinst/devices/graphics.py
@@ -193,6 +193,7 @@ class DeviceGraphics(Device):
     filetransfer_enable = XMLProperty("./filetransfer/@enable", is_yesno=True)
     gl = XMLProperty("./gl/@enable", is_yesno=True)
     rendernode = XMLProperty("./gl/@rendernode")
+    zlib_compression = XMLProperty("./zlib/@compression")
 
 
     ################## 
```

Notice that this patch doesn't do much else, like validate that the value passed in is actually valid. The general rule is to leave this up to libvirt/qemu to complain. We should only add extra validation if it's very important to prevent users from shooting themselves in the foot.


## Step 3: Command line handling

The next step is to set up command line handling. In this case we are adding a sub option to the --graphics command. 
Check out the output of `./virt-xml --graphics=help` to see the available sub options. Open up virtinst/cli.py and search for '--graphics', you'll find a comment with a ParserGraphics class defined after it. That's where we plug in new sub options.

The `cls.add_arg` registers the sub option: first argument is the name we want to expose on the cli (`zlib.compression`), second argument is the python class property name we defined above (`zlib_compression`). The cliname should mirror the XML, with segments separated by '.'. Follow the existing examples.

Some options need to do special handling. Look at the surrounding code for examples if you need inspiration.

Our patch looks like:

```diff
diff --git a/virtinst/cli.py b/virtinst/cli.py
index 3fa32e31..eef85f49 100644
--- a/virtinst/cli.py
+++ b/virtinst/cli.py
@@ -3205,6 +3205,7 @@ class ParserGraphics(VirtCLIParser):
         cls.add_arg("mouse.mode", "mouse_mode")
         cls.add_arg("filetransfer.enable", "filetransfer_enable",
                     is_onoff=True)
+        cls.add_arg("zlib.compression", "zlib_compression")
 
         cls.add_arg("gl.enable", "gl", is_onoff=True)
         cls.add_arg("gl.rendernode", "rendernode")
```

After this bit is applied, you'll see `zlib.compression` appear in the `virt-xml --graphics=help` output.

A simple way which often works to test the sub option is with `virt-xml --build-xml`:

```sh
./virt-xml --connect test:///default --build-xml --graphics zlib.compression=FOO

<graphics type="spice" port="-1" tlsPort="-1" autoport="yes">
  <zlib compression="foo"/>
  <image compression="off"/>
</graphics>
```

## Step 4: Unit test XML generation

If you run the test suite right now, you may see a new failure. This is because the test suite has some special tracking to ensure that every command line option is tested. You just added a new option and it isn't tested yet, so you will see failures (if you started with a fully passing test suite). We will fix that now.

Open tests/clitest.py, and search for `--graphics`. You'll find mul

 diff --git a/tests/xmlparse.py b/tests/xmlparse.py  
 index a2448d2..397da45 100644  
 --- a/tests/xmlparse.py  
 +++ b/tests/xmlparse.py  
 @@ -559,6 +559,7 @@ class XMLParseTest(unittest.TestCase):  
      check("channel_cursor_mode", "any", "any")  
      check("channel_playback_mode", "any", "insecure")  
      check("passwdValidTo", "2010-04-09T15:51:00", "2011-01-07T19:08:00")  
 +    check("defaultMode", None, "secure")  
    
      self._alter_compare(guest.get_xml_config(), outfile)  


The initial XML comes from tests/xmlparse-xml/*, and is initialized at the start of the function. But in our case, we don't need to manually alter that. So make the change, and rerun 'python setup.py test --testfile xmlparse.py' and...

Things broke! That's because the generated XML output changed, and contains our new defaultMode value. So we need to update the known-good XML files we compare against. The easiest way to do that is to run 'python setup.py test --testfile xmlparse.py --regenerate-output'. Run 'git diff' afterwards to ensure that only the graphics file was changed.

Finally, run 'python setup.py test' and ensure the rest of the test suite doesn't regress compared to the initial run you did in Step 0.

For cases where you added non-trivial command line handling, take a look at tests/clitest.py, where we run a battery of command line parsing tests. You likely want to extend this to verify your command line works as expected.

Also, if you want to add an entirely new command line option that maps to an XML block, this commit adding the --memtune option is a good reference.


Step 4) Documentation?

For each new option sub property, the general rule is we don't need to explicitly list it in the man page or virt-install/virt-xml --help output. The idea is that command line introspection and libvirt XML documentation should be sufficient. However, if your command line option has some special behavior, or is particularly important, consider extending man/virt-install.pod.


Step 5) Submit the patch!

So your patch is done! git commit -a && git send-email -1 --to virt-tools-list@redhat.com or simply drop it in a bug report. If you have any questions or need any assitance, drop us a line.

(update 2015-09-04: Point git links to github)