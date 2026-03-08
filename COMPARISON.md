# Comparison: UDP vs TCP vs HTTP

## Overview

The three implementations solve the same core problem: teleoperate a Unity robot and retrieve camera snapshots from a simulated scene. The main difference is the communication model used between the Unity server and the external client.

## UDP

### Advantages

- Very low overhead.
- Connectionless communication.
- Fast snapshot exchange in localhost setups.
- Simple for one-shot messages and lightweight control commands.

### Limitations

- No delivery guarantee.
- No ordering guarantee.
- A lost packet means a lost frame or a lost command.
- Large JPEG payloads can be unreliable outside a local machine or local network.

### Best fit

UDP is a good choice when low latency matters more than reliability and the environment is controlled.

## TCP

### Advantages

- Reliable delivery.
- Ordered byte stream.
- Better integrity for image transmission.
- More robust than UDP when frame completeness matters.

### Limitations

- More protocol overhead.
- Connection management is required.
- If the connection stalls, the stream also stalls.

### Best fit

TCP is a strong option when the system must preserve full frames and command ordering with minimal application-side recovery logic.

## HTTP

### Advantages

- Very easy to inspect and debug.
- Clear request/response model.
- Simple integration with external tools and scripts.
- Natural way to expose snapshots through a well-known application protocol.

### Limitations

- Highest overhead of the three approaches.
- Less efficient for continuous real-time streaming.
- Each request introduces extra protocol work compared to raw UDP or TCP sockets.

### Best fit

HTTP is a good option for integration, testing, and service-style access, especially when simplicity and interoperability are more important than raw transport efficiency.

## Final Comparison

- UDP is the lightest and fastest, but also the least reliable.
- TCP is more reliable and preserves frame integrity, at the cost of extra overhead.
- HTTP is the easiest to consume and debug, but it is the most heavyweight option.

## Conclusion

For this lab:

- UDP is appropriate for the original tutorial and low-latency local experiments.
- TCP is the most balanced protocol if reliability is the priority.
- HTTP is the easiest solution for presentation, interoperability, and clean service exposure.

If I had to choose one implementation for a robust lab submission, I would choose TCP for transport reliability, and HTTP when ease of integration is the main goal.
