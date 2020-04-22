# Torpedo
## Intra-Module communication protocol

A proposal for communicating between modules using standard patch cables.

Layer 1 - Physical
Links are unidirectional using patch leads from one output port to one or more input ports.

Layer 2 - Data Link
The fundamental data packet is a 16-bit number represented within the floating point number that is the raw data mechanism of the patch infrastructure. Assuming that the float values used are at least as accurate as IEEE 754 single point precision floating point numbers, then a positive integer between 0 and 65535 can be accurately transmitted when represented as a floating point number between 0.0f and 65535.0f.  A single such 16-bit number can be transmitted per sample frame, a raw baud rate of at least 705.6Kbps   (16-bits * 44,100 Hz).

Layer 3 - Network
The network is point to point, uni-directional with inherent multicast capability

Layer 4 - Transport
Each 16-bit packet comprises 8-bits of control signals and 8-bits of data from the layers above. Giving a message baud rate of 352.8Kbps
[Detail](Layer-4-Transport)

Layer 5 - Session
Messages are sent as packets comprising a 16 packet header, a variable length payload, and a 4 byte terminator. Out of band abort messages are available.

Layer 6 - Presentation
The message is addressed using a vendor and module slug, version number and message specific type identifier. Any module WILL receive any message sent to it. It MAY ignore any message that it chooses to. It MAY accept any message irrespective of the vendor and module slug.

Layer 7 - Application
