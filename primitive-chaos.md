## Objective 

Describe the Chaos communication primitive.

## Description

### Availability
Available for the [sky mote](platform-sky) only. 

### Compatibility
Not compatible with the [interference detection](feat-interference-detect). 
Compatible with all the other features.

## Using the feature 
Using this primitive requires to enable the [switching primitive feature](feat-switching-primitives).

Chaos is a rather complex primitive, introduced in the following paper
> *Chaos: Versatile and Efficient All-to-all Data Sharing and In-network Processing at Scale*  
Olaf Landsiedel, Federico Ferrari, Marco Zimmerling   
Proceedings of the 11th ACM Conference on Embedded Networked Sensor Systems (SenSys) 2013.  
[ [Paper](http://doi.acm.org/10.1145/2517351.2517358) ] 

The documentation and settings for using this primitive can be found directly in the code (see the example below).

## Example

The `baloo-test-chaos` application (see `\examples`) provides an example of the use of this primitive.