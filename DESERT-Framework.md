DESERT Underwater is a suite of publicly available C++ libraries that enhance the NS-MIRACLE simulator providing tools enabling the development and deployment of underwater network protocols.

All the layers of the ISO/OSI stack are implemented with the goal to provide protocols specifically built for underwater acoustic networks, with a focus on the physical and data link ones in order to exploit the distinctive traits of this channel.

## Installation

The installation procedure is available in the [official doxygen documentation](https://signetlabdei.github.io/DESERT_Underwater_doc/html/INSTALL1.html), and you can choose both the release and the development version.

For the last case after completing the procedure make sure to run the command that appears in the shell to link the binaries before executing ns scripts. Include it in the bashrc file if you do not want to write it each time you open a terminal.

## Usage

The DESERT framework works on the top of the NS simulator, so every underwater network must be configured using TCL scripts.

In the folder `/DESERT_Framework/DESERT/samples/desert_samples` you can find some example scripts implementing different protocol stacks. A useful configuration is the `uwApplication` and it is possible to execute is by running ns.

```console
ns Application/test_uwApplication.tcl
```

Now you have a full acoustic network running with a simulated underwater channel. In the Tutorials sections further configurations using real channels are proposed.