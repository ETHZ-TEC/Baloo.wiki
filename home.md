# Baloo

Baloo is a design framework for network stacks based on Synchronous Transmissions (i.e., using a flooding protocol like [Glossy](https://sourceforge.net/p/contikiprojects/code/HEAD/tree/ethz.ch/glossy/) as underlying communication primitive). Baloo is flexible enough to implement a wide variety of network layer protocols, while introducing only limited memory and energy overhead. 

Using Baloo, one can relatively easily re-implement network layer protocols like the [Low-power Wireless Bus](https://github.com/ETHZ-TEC/LWB/blob/master/doc/papers/LWBSenSys12.pdf), [Crystal](http://disi.unitn.it/~picco/papers/ipsn18.pdf), and [Sleeping Beauty](http://www.chayansarkar.com/papers/chayan_mass16.pdf).

The general concept of Baloo and its working principles have been presented in the following paper. 
> *Synchronous Transmissions Made Easy: Design Your Network Stack with Baloo*  
Romain Jacob, Jonas Bächli, Reto Da Forno, Lothar Thiele   
Proceedings of the 2019 International Conference on Embedded Wireless Systems and Networks (EWSN) 2019.  
[Direct Link](https://www.research-collection.ethz.ch/handle/20.500.11850/324254)

This wiki contains the detailed documentation of all Baloo mechanics and features, how they are implemented and how to use them for your own designs. In addition, the Baloo source files contain detailed Doxygen comments. The Doxygen documentation can be generated using the following commands
```
cd <path-to-baloo-directory>/tools/doxygen/
make html
```
This generates the complete documentation for Contiki-NG. Documentation of Baloo files can be directly accessed at `/tools/doxygen/html/group__gmw.html`

Unless explicitly stated otherwise, all Baloo sources are distributed under the terms of the [3-clause BSD license](license). This license gives everyone the right to use and distribute the code, either in binary or source code format, as long as the copyright license is retained in the source code.

> This repository contains an implementation of Baloo using the [Contiki-NG](http://contiki-ng.org/) operating system. Minor modifications of the original OS code where made. See the [list of modified files](Contiki-change-files-log) (and rational for changes, whenever appropriate).

## Online presence
* GitHub repository   [github.com/ETHZ-TEC/Baloo](https://github.com/ETHZ-TEC/Baloo)
* Project webpage [www.romainjacob.net/baloo/](http://www.romainjacob.net/research/baloo/)

# Getting started
- [Setting up Contiki-NG](Contiki-install)
- [Build and run your first network stack](/Baloo/Baloo-build-and-run)

# Programming with Baloo
- [Overview of Baloo](/Baloo/Baloo-overview)
- [Program flow](/Baloo/Baloo-program-flow)
- [Control packet](/Baloo/Baloo-control-packet)
- [State-machine](/Baloo/Baloo-state-machine)
- [Callback functions](/Baloo/Baloo-callbacks)
- [Pre- and Post-Processes](/Baloo/Baloo-pre-post-processes)
- [Time scales](/Baloo/Baloo-Time-Scales)
- [Debugging common problems](/Baloo/Baloo-debugging)

# Advanced features

### Functionalities
- [Interference detection](/Features/feat-interference-detect)
- [Advanced state machine](/Features/feat-adv-state-machine)
- [Switching between primitives](/Features/feat-switching-primitives)

### Scheduling 
- [Contention slots](/Features/feat-contention-slots)
- [Per-slot configuration](/Features/feat-slot-config)
- [Static control](/Features/feat-static-control)
- [Slot- and round-skipping](/Features/feat-slot-skipping)
- [Slot repeat](/Features/feat-slot-repeat)

### Radio settings

- [Channel hopping](/Features/feat-channel-hopping)
- [Transmit power setting](/Features/feat-TX-power)

# Platform, primitives, and network stacks

The richness of the Baloo framework lies in the variety of [embedded platforms](#Supported-platforms) and [synchronous transmission primitives](#Supported-primitives) supported. Using those, a range of [network stacks](#Available-network-stacks) have been implemented and made available.

Baloo is meant to live and expend! If you are interested in adding your own platforms, primitives, or stacks, don't hesitate to [get in touch!](mailto:jacobr@ethz.ch

### Supported Platforms
- [sky: Tmote Sky / TelosB](/Platform/platform-sky)
- [dpp-cc430: TI CC430 SoC](/Platform/platform-dpp-cc430)

### Supported Primitives
- [Glossy](/Primitive/primitive-glossy)
- [Chaos](/Primitive/primitive-chaos)
- [Strobing](/Primitive/primitive-strobing)

### Available network stacks
- [Low-power Wireless Bus](/Stacks/stack-LWB)
- [Crystal](/Stacks/stack-Crystal)
- [Sleeping Beauty](/Stacks/stack-SleepingBeauty)

# Future developments
- [Porting Baloo](/Baloo/Baloo-port)
- [Work-in-progress](/Baloo/Baloo-wip)
