# UDP Socket Programming (Python)

A small Python project that passes text messages between three programs using UDP sockets.

## How it works

`client.py` → `forwarder.py` → `server.py`

- **client**: reads text you type and sends it to the forwarder
- **forwarder**: receives each message and passes it on to the server
- **server**: prints every message it receives

Typing `bye` ends the programs.

## CRC versions

`clientcrc.py`, `forwardercrc.py` and `servercrc.py` add error detection with a CRC32 checksum.

- The client attaches a CRC32 checksum to each message.
- The forwarder simulates a faulty network: about 40% of the time it modifies the message but keeps the original checksum.
- The server recomputes the checksum and prints "CRC32 check passed" or "CRC32 check failed", so it catches the corrupted messages.

## How to run

Open three terminals and start them in this order:

```
python3 server.py 9000
python3 forwarder.py 8000 9000
python3 client.py 127.0.0.1 8000
```

For the CRC versions, use `servercrc.py`, `forwardercrc.py` and `clientcrc.py` with the same arguments.

## What I practiced

Python sockets, UDP, command-line arguments, checksums, and simulating network errors.
