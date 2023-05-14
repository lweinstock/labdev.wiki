# General Principles
Work in progress...

### Representation of Physical Objects

`ld_interface`s and `device`s are objects representing a physical piece of hardware, that is unique in the world (e.g. usb interface, lab instrument, etc.). These logical objects represent the state of that hardware. Therefore these `ld_interface`s and `device`s cannot be copied (no copy ctor, no  copy assign) or initialised without being connected to a physical device (no default ctor). If necessary objects can be moved using `std::move()` (default move ctor and move assign). If the `ld_interface` or `device` is required in multiple locations or as an member to a class, use raw or smart pointers (`std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`):

```c++
auto ip_shared = std::make_shared<tcpip_interface>( ip_address("192.168.0.1", 10001) );
auto ip_unique = std::make_unique<tcpip_interface>( ip_address("192.168.0.1", 10001) );
```

* An empty (unconnected) ld_interface is not really useful at all...
* If an empty device or ld_interface could exist (default ctor), then one would have to check if it is actually connected before doing any device I/O (cumbersome...)
* Better: No default ctor for devices or ld_interfaces, once the object is created it is valid and can be used!
