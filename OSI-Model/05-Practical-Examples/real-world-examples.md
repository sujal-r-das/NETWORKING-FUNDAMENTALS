# OSI Model – Practical Examples

These examples use the OSI model as a way to describe the functions involved. Real systems may combine several OSI-layer responsibilities in the same software or protocol.

## Example 1: Opening a website

1. **Application (L7):** The browser uses web protocols such as HTTP or HTTPS to request content.
2. **Presentation (L6):** Data representation and security functions, such as encryption through TLS, are involved.
3. **Session (L5):** Communication-session functions help maintain an ongoing exchange.
4. **Transport (L4):** TCP or another transport protocol carries data between the relevant endpoints; ports identify services.
5. **Network (L3):** IP addressing and routing move packets across networks.
6. **Data Link (L2):** Frames carry packets across each local link, using link-layer addressing.
7. **Physical (L1):** Bits are sent as signals over Wi-Fi, copper or fiber.

The receiving device processes the data up the stack so the application can use it.

## Example 2: Sending an email

- **L7:** An email application uses a mail protocol such as SMTP to send a message.
- **L6:** Text and attachments use defined data formats and encodings; secure connections may use TLS.
- **L5:** Session-related functions manage the communication exchange.
- **L4:** A transport protocol carries the data between endpoints.
- **L3:** IP routes packets to the destination network.
- **L2:** Frames move data over each local link.
- **L1:** Signals carry the bits.

## Example 3: Sending data to another device on the same LAN

- The application creates data to send.
- The Transport layer identifies the destination service using a port.
- The Network layer identifies the destination IP address.
- The Data Link layer prepares a frame for the next local hop using a destination MAC address.
- The Physical layer transmits the frame as bits/signals.

## Key idea

When data is sent, it is commonly described as moving **down** the layers on the sender. At the receiving device, it moves **up** the layers. This is called encapsulation and decapsulation.
