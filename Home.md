# Interfaces, Protocols, and Devices

The `labdev` provides software interfaces for USB, TCP/IP, and serial communication with measurement instruments typically used in laboratory environments (e.g. oscilloscopes, power supplies, function generators, etc.). These communication interfaces provide a common interface defined by the abstract base class `ld_interface`. All interfaces inheriting `ld_interface` have to implement a common `read_raw()` and `write_raw()` method as a basic way to send bytes to and read bytes from the instrument. 

Protocol classes use `ld_interface`s to provide common functionality e.g. SCPI defines an ASCII-based protocol with functions all devices using the SCPI protocol have to implement like `*IDN?\n` or `*RST\n`.

Devices use protocol and interface classes to provide functionality to the user e.g. reading the trace of an oscilloscope or apply a new frequency to a function generator.

Interfaces and devices are objects representing the status of physical interfaces or instruments. To maintain consistency these objects cannot be copied (no copy ctor, no copy assignment), instead pointers should be used if necessary (`std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`, or raw pointers). Additionally, interfaces and devices have no default ctor since in order to provide functionality to the user they have to be connected to a physical object.

