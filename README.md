*This project has been created as part of the 42 curriculum by makboga.*

# NetPractice

## Description

NetPractice is a networking fundamentals project from 42 School. The goal is to solve 10 levels of progressively complex network diagrams by configuring TCP/IP settings (IP addresses, subnet masks, and default gateways) to make the entire network operational.

This project provides hands-on experience with IPv4 addressing, subnetting, routing, and the roles of switches and routers in network communication.

## Instructions

### How to Run the Training Interface

1. Run the interface: `./run.sh` or manually: `python3 -m http.server 49242`
2. Navigate to `http://localhost:49242` in your browser
3. Enter your intra login in the practice tab
4. Complete each level by adjusting IP addresses, subnet masks, and gateways
5. Click "Check again" to validate your configuration
6. Export your configuration using "Get my config" before proceeding to the next level

### Submission Requirements

- **10 configuration files** (one per level) must be submitted at the repository root
- Files must be named: `level1.json`, `level2.json`, ..., `level10.json`
- All files must be exported using the "Get my config" button from the training interface

## Resources

### Networking Concepts Studied

- **TCP/IP Addressing**: IP structure, CIDR notation, network vs host portions
- **Subnet Mask**: Separates network and host portions, common masks (/24, /25, /26, /30)
- **Default Gateway**: Router interface for exiting local network
- **Routers**: Layer 3 devices connecting different networks, routing tables
- **Switches**: Layer 2 devices operating with MAC addresses
- **OSI Layers**: Layer 2 (Data Link - switches), Layer 3 (Network - routers, IP), Layer 4 (Transport - TCP/UDP)

### Documentation and References

- 42 Network Training Interface
- RFC 1918 (Private IP addressing)
- Subnet calculators and reference tables
- Online networking tutorials (TCP/IP, subnetting, routing)

## AI Usage

- **AI tools used**: GitHub Copilot, ChatGPT
- **Purpose**: Understanding networking concepts, clarifying calculations, troubleshooting, and documentation
- **Learning approach**: AI was used as a learning aid to explain concepts, not to solve levels directly
- **Original work**: All 10 configuration files were completed manually through the training interface


