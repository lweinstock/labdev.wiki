# General Principles
Work in progress...

### Representation of Physical Objects

`ld_interface`s and `device`s are objects representing a physical piece of hardware, that is unique in the world (e.g. usb interface, lab instrument, etc.). These logical objects represent the state of that hardware. Therefore these `ld_interface`s and `device`s cannot be copied (no copy ctor, no  copy assign) or initialised without being connected to a physical device (no default ctor). If necessary objects can be moved using `std::move()` (default move ctor and move assign). If the `ld_interface` or `device` is required in multiple locations or as an member to a class, use raw or smart pointers (`std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`). If you need an `ld_interface` or `device` in a STD container consider the following:

```c++
labdev::ip_address conf("192.168.0.1", 10001);
labdev::tcpip_interface tcpip(conf);
std::vector<labdev::tcpip_interface> ip_vec;
ip_vec.push_back(tcpip); // Compiler error; copy ctor of tcpip_interface has been deleted!
```

Instead use

```c++
labdev::ip_address conf("192.168.0.1", 10001);
std::vector<labdev::tcpip_interface> ip_vec;
ip_vec.push_back(labdev::tcpip_interface(conf)); // No compile error, uses the move ctor
```

* An empty (unconnected) ld_interface is not really useful at all...
* If an empty device or ld_interface could exist (default ctor), then one would have to check if it is actually connected before doing any device I/O (cumbersome...)
* Better: No default ctor for devices or ld_interfaces, once the object is created it is valid and can be used!
