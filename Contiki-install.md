# Setting up Contiki-NG

To compile and run Baloo applications, you first need to a working setup for Contiki-NG. Follow the instructions provided in the [Contiki-NG documentation](https://github.com/contiki-ng/contiki-ng/wiki). You can choose any type of installation (either a native toolchain or a Docker or Vagrant image).

You **do not need** to download of clone the Contiki-NG repository. All necessary source files from Contiki are included in the Baloo repository.

> Minor modifications were made to the original Contiki-NG sources. Minor modifications of the original OS code where made. See the [list of modified files](Contiki-change-files-log) (and rational for changes, whenever appropriate). It is part of ongoing work to [fully integrate Baloo](Baloo-wip) in Contiki-NG. 

--- 
Next step > [Build and run your first network stack with Baloo](Baloo-build-and-run)