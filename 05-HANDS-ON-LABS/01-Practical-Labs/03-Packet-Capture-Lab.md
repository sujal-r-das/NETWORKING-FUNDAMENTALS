# Packet Capture Lab — tcpdump

Packet capture is useful for observing protocol behaviour. Capture only traffic you are authorised to inspect.

## Capture DNS queries on your own machine
```bash
sudo tcpdump -ni any port 53
```
In another terminal, run `dig example.com`, then stop capture with Ctrl+C.

## Capture ICMP during a ping
```bash
sudo tcpdump -ni any icmp
ping -c 4 1.1.1.1
```

## Save a small capture file
```bash
sudo tcpdump -ni any -c 50 -w lab-capture.pcap
```
Open the file in Wireshark if installed. Treat packet captures as sensitive: they may contain hostnames, addresses and application metadata.

## Questions
- Which source and destination addresses appear?
- Which protocol is used?
- What request/response pattern can you identify?
- What information is visible, and what is encrypted?
