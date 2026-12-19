# Computer Networks Lab

Small Python socket-programming exercises covering DNS lookup, UDP messaging, and TCP file transfer. The client and server examples are designed to run locally for lab demonstrations.

## Requirements

- Python 3
- Two terminal windows for each client/server exercise

Run the server first, then start its client in a second terminal from the project directory.

## Experiments

### Experiment 2: DNS lookup over TCP

The client sends a domain name to the server, which resolves it using the system resolver and returns the IP addresses.

```powershell
python "Experiment-2(server).py"
python "Experiment-2(client).py"
```

The client and server use `127.0.0.1` on TCP port `5000` by default.

### Experiment 3: UDP messaging

The client sends messages to the server and displays its replies. Enter `exit` to end the exchange.

```powershell
python "Experiment-3(Server).py"
python "Experiment-3(client).py"
```

Both programs use `127.0.0.1` on UDP port `5001` by default.

### Experiment 4: TCP file transfer

The client asks for a file path and sends that file to the server. The server stores received files in `received_files`.

```powershell
python "Experiment-4(server).py"
python "Experiment-4(client).py"
```

The client connects to `127.0.0.1` on TCP port `5001` by default. Run the server from the project directory so received files are saved in the included `received_files` folder.

The server listens on all network interfaces. Use this example only on a trusted lab network; for a different server computer, change `SERVER_HOST` in the client to that computer's address.

## Example output

The `Output(...)` PNG files in the project directory are screenshots from the experiments.
