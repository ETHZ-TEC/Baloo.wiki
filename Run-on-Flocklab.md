The Baloo repository contains support for running the code on [FlockLab](http://flocklab.ethz.ch/), a wireless sensor network testbed, developed and run by the [Computer Engineering and Networks Laboratory](https://tec.ee.ethz.ch/) at ETH Zurich.

## FlockLab Setup
To use FlockLab, you will need to register a user account (see the [FlockLab Quick Start Guide](https://gitlab.ethz.ch/tec/public/flocklab/flocklab/-/wikis/Man/QuickStart) for details).

Once you have a user account, you can schedule tests and download results via the web interface. Additionally, a Python package call [`flocklab-tools`](https://pypi.org/project/flocklab-tools/) allows to do everything from the command line. You can install it using `pip`
```bash
pip install flocklab-tools
```

## Running Baloo on FlockLab

To run Baloo projects on FlockLab, you need a user account and the `flocklab-tools` package installed (see [FlockLab Setup](#FlockLab-Setup)).

Most examples included in the Baloo repository can be run on FlockLab. The main differences when running for FlockLab are the mapping of the GPIO lines and the IDs of nodes used in your source code; in other words, there are no functional differences when running on FlockLab.

The files related to FlockLab can be found under `tools/flocklab`. In particular, it contains a Makefile providing some custom rules, shortly described below
- `flocklab_xml`  
Produce a FlockLab XML test file including the firmware binary in the right format.  
All other settings are unchanged (see `tools/flocklab/flocklab2-<TARGET>-template.xml`).
- `flocklab_test`  
Run `flocklab_xml` then schedule the corresponding test
- `flocklab_fetch TESTID=<your-test-id>`  
Download and extract the results of the FlockLab test number `TESTID`
- `flocklab_viz TESTID=<your-test-id>`  
Run `flocklab_fetch` then render the GPIO traces in your web-browser

## Example Command
```bash
cd <Baloo_path>/examples/baloo-test
make TARGET=sky FLOCKLAB=1 all flocklab_test
# After the test has been run...
make TARGET=sky flocklab_viz TESTID=<your-test-id>
```