# Troubleshooting

## Test the communication

The computer running the app must be able to reach each camera node on three ports. The defaults are `5550`, `5551` and `5552`.

On Linux, run the following command on the main computer. If it reports an error, check the network connection and make sure the node software is running.

```sh
nc -zv wiggle1_OR_OTHER_HOSTNAME 5550 5551 5552
```
