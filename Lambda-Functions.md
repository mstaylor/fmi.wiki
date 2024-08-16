For the UVA DS5110 course, we have deployed two AWS Lambda functions:

1) fmi_init
2) fmi_executor

fmi_init allow for initialization python code and creates payloads that are passed to the fmi_executor function.
In the following example, this function calls the rendezvous server as a sanity check and then creates the necessary payloads:

```python
import json
import ctypes
import socket
import os

class PeerConnectionData(ctypes.Structure):
    _fields_ = [
        ("ip", ctypes.c_uint32),  # IPv4 address
        ("port", ctypes.c_uint16)
    ]

def lambda_handler(event, context):
    # TODO implement

    #print("receiving event: ", event)

    comSocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    comSocket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEPORT, 1)
    comSocket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    comSocket.connect(("rendezvous.uva-ds5110.com", 10000))

    print("initializing rendezvous to remove all client pairs that may exist")

    byteString = bytes("delete_pairs", 'utf-8')
    comSocket.sendall(byteString)

    comSocket.close()

    bucket = event["bucket"]
    script = event["script"]
    world_size = event["world_size"]


    result = []


    for i in range(0, int(world_size)):
...
```

