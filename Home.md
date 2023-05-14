# General Principles
Work in progress...

### Representation of Physical Objects

ld_interfaces and devices are objects representing a physical piece of hardware, that is unique in the world (e.g. usb interface, lab instrument, etc.). These logical objects represent the state of that hardware. Therefore these ld_interfaces and devices cannot be copied (no copy ctor) or initialised without being connected to a physical device (no default ctor).

* An empty (unconnected) ld_interface is not really useful at all...
* If an empty device or ld_interface could exist (default ctor), then one would have to check if it is actually connected before doing any device I/O (cumbersome...)
* Better: No default ctor for devices or ld_interfaces, once the object is created it is valid and can be used!
