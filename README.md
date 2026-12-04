# minitalk — talking through UNIX signals

A small client/server communication program in C where data is exchanged **only through UNIX signals** — a 1337 Coding School project.

> Note: in this repository the source code currently sits inside the `mnt/` folder, and this README replaces the original misspelled `READEME.md` (its full text is preserved below).

## Original project notes

The goal of this project is to create two executables: a server and a client.
- The client will send information (a string) to the server using UNIX signals.
- The server must correctly receive and interpret this information, then display it.
The Makefile is used to easily compile the server and the client executables
Behaviour:
By running the server executable we start up the server and it displays its process id:

By running the client with the process id from the server we can send strings to the server

Server receives bits containing the information, translates them to characters and prints the result as a string:

Additional behaviour:
The client can also send Unicode format characters

The server interprets and displays them correctly

## What I learned

- UNIX signals (`SIGUSR1` / `SIGUSR2`) and bit-by-bit data transmission
- Process IDs, signal handlers and acknowledgements
- Unicode handling at the byte level

## Build & run

```bash
make            # builds server and client (see the Makefile in the source folder)
./server        # prints its PID
./client <PID> "your message"
```

## About

A [1337 Coding School](https://1337.ma) (42 Network) project by Oussama Alaoui Chrifi.

## License

MIT — see [LICENSE](LICENSE).
