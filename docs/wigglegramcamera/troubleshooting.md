# Wigglecam troubleshooting {#troubleshooting}

## Test the communication

Wigglecam 0.5 uses four TCP ports per node. The default base port is `5550`.

| Default port | Purpose                               |
| ------------ | ------------------------------------- |
| `5550`       | Capture trigger                       |
| `5551`       | Low-resolution preview                |
| `5552`       | High-resolution capture               |
| `5553`       | Frame timing for synchronized capture |

On the computer running the app, test each node. On Linux, replace `wiggle0` with the node's hostname or IP address. If you changed **Base Port**, test that port and the next three.

```sh
nc -zv wiggle0 5550 5551 5552 5553
```

If a check fails, verify the node address, Ethernet connection and `wigglecam-node` service. A working preview alone doesn't confirm that frame timing reaches the app.
