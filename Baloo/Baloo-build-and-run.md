# Build and run your first network stack with Baloo

This page describe the step-by-step instructions to get the Baloo source files, and build/run an example application. It requires a working setup for Contiki-NG (see [this page](Contiki-install) for instructions). This guide as been tested on a Native Linux installation (16.04 LTS).

### Objective 
Compile and run the `baloo-minimal` network stack for the [TelosB/sky](platform-sky) platform.

### Procedure
Download or clone the Baloo repository.
```
git clone git@github.com:ETHZ-TEC/Baloo.git
```
Open a terminal and move to the Baloo application you want to compile; in this example, `baloo-minimal`.
```
cd <absolute-path-to-Baloo-repository>/examples/baloo-minimal/
```
To compile the application for the [sky mote](platform-sky):
```
make TARGET=sky
```
Alternatively, you can use the `savetarget` rule to avoid having to specify the TARGET for each compilation:
```
make TARGET=sky savetarget
```
Flash the application on a connected platform with either of the following command.
```
make upload
<or>
make baloo-minimal.upload
```
Login to the serial interface to get the debug output from the application
```
make login
```

That's it :-)

---

To get more information about how Baloo works, and most importantly how to **design your own applications** using Baloo, refer to the [Programming with Baloo](home#programming-with-baloo) section of the documentation.
