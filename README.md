# Multi-Threaded Ping-Pong Chat Application

A networking coursework project that explores client/server messaging through a relay server. The C# examples progress from a simple relay to threaded clients and servers, with additional MPI-oriented variants.

## Included implementations

- `Thread Client.txt`, `Thread Relay.txt`, and `Thread Server.txt` — multi-threaded socket workflow
- `Simple Relay.txt` — basic relay implementation
- `MPI Client.txt`, `MPI Relay.txt`, and `MPI Server.txt` — MPI-oriented variants

The protocol examples exchange messages of up to 250 bytes and demonstrate socket setup, connections, relaying, threads, and coordinated shutdown.

## Running the examples

The files under `Codes/` contain C# source stored as `.txt` so the alternatives can be compared side by side. To run one implementation:

1. copy the matching client, relay, and server files into C# console projects as `.cs` source files;
2. configure their host addresses and ports for your machine;
3. start the server, then the relay, then the client;
4. use localhost while experimenting on a single computer.

The proposal, report, and presentation explain the design and testing context. Use the examples only on networks and systems you are authorized to access.
