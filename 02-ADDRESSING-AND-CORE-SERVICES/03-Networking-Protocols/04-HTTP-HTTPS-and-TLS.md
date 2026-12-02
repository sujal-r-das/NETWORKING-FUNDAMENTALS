# HTTP, HTTPS and TLS

HTTP is an application-layer protocol used for web communication. A client sends a request and a server returns a response. HTTP methods include GET, POST, PUT, PATCH and DELETE. Status codes are grouped into classes: 1xx informational, 2xx success, 3xx redirection, 4xx client error and 5xx server error.

HTTPS is HTTP protected by TLS. TLS provides encryption, integrity protection and server authentication (and can support client authentication). Certificate validation helps a client verify the server's identity for a hostname.

## Typical request journey
1. Resolve the hostname using DNS.
2. Establish transport connectivity (commonly TCP, or QUIC over UDP for HTTP/3).
3. Negotiate TLS for HTTPS (HTTP/3 integrates TLS 1.3 with QUIC).
4. Send the HTTP request and receive the response.

## Ubuntu / CLI practice
```bash
curl -I https://example.com
curl -v https://example.com
openssl s_client -connect example.com:443 -servername example.com
```

Do not paste private keys, cookies or authorization headers into public logs. A certificate warning should be investigated, not blindly bypassed.

**Mini mission:** use `curl -I` and identify the HTTP status code plus two response headers. Explain what they tell you.
