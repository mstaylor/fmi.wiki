This repository is a fork of the Function Message Interface (FMI) repository which can
be found [here](https://github.com/spcl/fmi).  FMI provides an interface modeled after MPI 
and supports both collectives and point-to-point communication.


In order to execute collective operations on AWS, a [[Rendezvous Server]], 
an [[AWS Lambda Function|Lambda-Functions]] and a [[AWS Step Function|Step-Function]] is provided.

The AWS Step function's payload points to a bucket and script that can be used for FMI integration.

The following Python script is an example of what is required to initialized the FMI runtime.  We use world size
and rank to represent the number of functions to execute and the current executing function, respectively.  
An example script can be found [here](https://fmi-lambda-demo.s3.amazonaws.com/scripts/fmi-test.py)

```python
import fmi
import sys
import numpy as np


num_nodes = int(sys.argv[1])
node_id = int(sys.argv[2])
comm = fmi.Communicator(node_id, num_nodes, "../../config/fmi.json", "Test", 512)

comm.hint(fmi.hints.fast)

comm.barrier()

if node_id == 0:
    # send / recv
    comm.send(42, 1, fmi.types(fmi.datatypes.int))
    comm.send(14.2, 1, fmi.types(fmi.datatypes.double))
```

