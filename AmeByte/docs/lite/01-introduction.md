# AmeByte Lite
**by Thyst**

**Version**: 1.0.0
**Platform**: Roblox
**Language**: Luau
**Package Format**: Source Code (ModuleScripts)
## Introduction

AmeByte Lite is a networking module for Roblox experiences, designed to make client-server communication easier to manage

It provides a structured packet-based communication system with schema-based data serialization, allowing developers to define, send, and receive data between the client and server.

AmeByte Lite is designed with a balanced approach to simplicity, reliability and efficiency. Its beginner-friendly structure makes it easier for new developers to get started while providing useful networking features for more experienced developers
## Features

- **Packet System** - Create and manage named packets with unique identifiers and predefined data schemas.
- **Data Serialization** - Convert structured data into buffers for network transmission and deserialize received data.
- **Reliable Communication** - Use Roblox RemoteEvents for reliable packet communication.
- **Unreliable Communication** - Use Roblox UnreliableRemoteEvents for communication where guaranteed delivery is not required.
- **Schema Validation** - Validate packet schemas and data structures to help prevent invalid data from being serialized.
- **Rate Limiting** - Apply configurable server-side rate limits using a Token Bucket algorithm to control incoming packet requests.
- **Player Cleanup** - Automatically clean up player-specific rate limit data when a player leaves the experience.
## Design Philosophy

AmeByte Lite follows four core principles:
- **Easy to Learn** - Keep the API and documentation understandable for developers of different experience levels.
- **Reliable by Design** - Include validation and error handling to help manage invalid data and unexpected situations.
- **Efficient** - Use buffer-based serialization and appropriate communication methods.
- **Developer Friendly** - Provide a structured system that is easy to understand, integrate, and maintain.
## Package Information

AmeByte Lite is distributed as Luau source code in ModuleScript format. Developers can integrate the module into their Roblox project using Roblox Studio.
## Intended Audience

AmeByte Lite is designed for Roblox developers of all experience levels, from beginners learning client-server communication to experienced developers building structured networking systems.
