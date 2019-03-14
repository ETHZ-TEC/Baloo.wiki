# Dual-Processor Platform - cc430

The [Dual-Processor Platform](https://gitlab.ethz.ch/tec/public/flocklab/wikis/Man/Targets) is a custom design from ETH Zurich. It allows to flexibly combine and connect two MCU, where one is dedicated to radio communication. A third MCU implements the [Bolt interconnect](http://doi.acm.org/10.1145/2809695.2809706) between the other two MCU.
Baloo is available for a version of the DPP embedding a [Texas Instrument (TI) CC430 System-on-Chip (SoC)](http://www.ti.com/product/CC430F6137).

A network of these 26 such platforms is available for public testing on the [FlockLab testbed](http://flocklab.ethz.ch).

### Key features
#### MCUs
- CC430F5147
- MSP432P401R (Rev.B)
- MSP430FR5969 (BOLT)
#### Radio
CC430 SoC, CC1101-based (868 MHz)

The radio SoC datasheet is available at http://www.ti.com/product/CC430F6137

## Supported primitives
- [Glossy](primitive-glossy)
- [Strobing](primitive-strobing)