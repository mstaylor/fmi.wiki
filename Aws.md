This repository is a fork of the Function Message Interface (FMI) repository which can
be found [here](https://github.com/spcl/fmi).  FMI provides an interface modeled after MPI 
and supports both direct and point-to-point communication.


In order to execute collective operations on AWS, a [[Rendezvous Server]], an [AWS Lambda Container]([[Lambda Functions]]) and a custom Step 
functions is used.

