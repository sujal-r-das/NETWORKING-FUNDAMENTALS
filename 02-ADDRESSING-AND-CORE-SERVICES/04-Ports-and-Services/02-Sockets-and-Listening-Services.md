# Sockets and Listening Services

## Key states
- **LISTEN:** a TCP server is waiting for incoming connections.
- **ESTABLISHED:** a TCP connection is active.
- **UDP socket:** UDP has no TCP-style connection state, though tools may display bound endpoints.

## Ubuntu commands
```bash
ss -tuln          # TCP/UDP listening sockets, numeric
ss -tuna          # all TCP/UDP sockets, numeric
sudo ss -tulpn    # include process details where permitted
```

## Local service check
```bash
systemctl status ssh
sudo systemctl enable --now ssh
```
The second command enables and starts OpenSSH server; install `openssh-server` first if it is absent. Expose SSH only with appropriate access controls.
