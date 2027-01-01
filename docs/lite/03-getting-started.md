### 3.1 Overview
AmeByte Lite is a networking library for Roblox that allows the server and clients to communicate by sending and receiving structured data through packets.

Instead of manually handling RemoteEvents and data structures, AmeByte Lite provides a packet-based system that helps organize network communication.

Core Concepts:
- **Packets** - Packets are used to define and organize the data exchanged between the server and clients. Each packet has a unique name and a predefined schema.
- **Schema** - A schema defines the structure and datatypes of the data contained in a packet. It ensures that data follows the expected format.
- **Datatypes** - Datatypes define how individual values are validated, serialized and deserialized when handling packet data.
- **Serialization and Deserialization** - Serialization converts structured data into a buffer for network transmission, while deserialization converts the received buffer back into structured data.
- **Reliability** - Determines whether a packet uses reliable or unreliable communication, depending on the intended use.
- **Rate Limiting** - Controls how frequently incoming packet requests can be processed to help prevent excessive requests.

These concepts work together to provide an organized way to handle networking communication between the server and clients.

### 3.2 Creating Your First Packet
#### 3.2.1 Understanding definepacket()

AmeByte Lite provides `ByteNet.definepacket()` to register packets that can be used for communication between the server and clients.

The function allows you to specify a packet name, schema, reliability, and optional rate limit configuration.

**Syntax**:
```lua
ByteNet.definepacket(name, schema, reliable, rateLimit)
```

**Arguments**:

| Argument    | Type    | Description                                                                 |
| ----------- | ------- | --------------------------------------------------------------------------- |
| `name`      | string  | The unique name used to identify the packet.                                |
| `schema`    | table   | Defines the structure and datatypes of the packet data.                     |
| `reliable`  | boolean | Determines whether the packet uses reliable or unreliable communication.    |
| `rateLimit` | table?  | Optional configuration for limiting incoming packet requests on the server. |
**Rate Limit Configuration**:
The `rateLimit` argument accepts a table with the following properties:

| Property     | Type    | Description                                               |
| ------------ | ------- | --------------------------------------------------------- |
| `capacity`   | integer | The maximum number of requests the Token Bucket can hold. |
| `refillRate` | integer | The number of tokens replenished per second.              |
Both properties must be positive integers.
If `rateLimit` is omitted, no rate limiting is applied to the packet.
#### 3.2.2 Defining Your First Packet

To create your first packet, use `ByteNet.definepacket()` inside a ModuleScript.
For example:
```lua
local folder = script.Parent
local ByteNet = require(folder.ByteNet)

ByteNet.init()

return {
    example1 = ByteNet.definepacket(
        "example1",
        {
            ex1 = "int16",
            ex2 = "float32",
            ex3 = "bool",
        },
        true,
        {
            capacity = 10,
            refillRate = 2,
        }
    ),
}
```
This example registers a packet named `example1` with three data fields.

The packet uses reliable communication and includes a rate limit configuration with a capacity of 10 tokens and a refill rate of 2 **tokens per second**.

**Note**: `ByteNet.init()` must be called before registering packets. Both the server and client must register matching packet definitions.
#### 3.2.3 Understanding the Packet Definition

Let's take a closer look at the packet schema:
```lua
{
    ex1 = "int16",
    ex2 = "float32",
    ex3 = "bool",
}
```
Each field represents a value in the packet data and must follow its specified datatype.

| Field | Datatype | Description                      |
| ----- | -------- | -------------------------------- |
| `ex1` | int16    | A signed 16-bit integer.         |
| `ex2` | float32  | A 32-bit floating-point number.  |
| `ex3` | bool     | A boolean value (true or false). |
The schema determines how packet data is validated, serialized, and deserialized.

**Reliability**:
The third argument determines the communication type:
- `true` - Uses reliable communication.
- `false` - Uses unreliable communication.

**Rate Limit**:
The fourth argument configures the packet's rate limiter.

In this example:
- `capacity = 10` - The bucket can hold up to 10 tokens.
- `refillRate = 2` - The bucket replenishes 2 **tokens per second**.

This configuration allows the server to control how frequently incoming requests for this packet are processed.

**Important**: The server and client must use matching packet names, schemas, and reliability settings.

### 3.3 Understanding Packet Definitions

A Packet Definition consists of Schema that describes the structure and data types of the information being sent between the Client and Server.

AmeByte Lite validates each Schema during packet definition to ensure that its structure, data types, and calculated size meet required rules.

Understanding these rules will help you create valid Packet Definitions and avoid common errors.
#### 3.3.1 Schema Structure

A Schema is a Lua table containing fields. Each field consists of a field name and its corresponding data type.

For example:
```lua
{
	Health = "int16",
	Speed = "float32",
	IsAlive = "bool"
}
```
Each field name must be a non-empty string and must not contain only whitespace.

A Schema can also contain nested tables, allowing you to organize related fields into nested structures.

For example:
```lua
{
	Player = {
		Health = "int16",
		IsAlive = "bool",
	},
	Position = {
		X = "float32",
		Y = "float32",
		Z = "float32",
	},
}
```
Nested Schemas are supported up to a maximum depth of 16 levels.
#### 3.3.2 Supported Datatypes

AmeByte Lite loads supported Datatypes from `Datatypes` folder during initialization.

To use a Datatype, specify its ModuleScript name as a string in the Schema.

For example:
```lua
{
	Health = "int16",
	Speed = "float32",
	IsAlive = "bool",
}
```
The supported Datatypes included in AmeByte Lite are:

| **Datatype** | **Description**              |
| ------------ | ---------------------------- |
| bool         | Boolean value                |
| float32      | 32-bit floating-point number |
| int8         | 8-bit signed integer         |
| int16        | 16-bit signed integer        |
| int32        | 32-bit signed integer        |
| uint8        | 8-bit unsigned integer       |
| uint16       | 16-bit unsigned integer      |
| uint32       | 32-bit unsigned integer      |
Additional Datatypes can be registered by placing compatible ModuleScripts inside the `Datatypes` folder before initialization.

Each Datatype Module must provide the following members:
- `write` - Write a value into a buffer.
- `read` - Reads a value from a buffer
- `validate` - Checks whether a value is valid for the Datatypes.
- `size` - Specifies the fixed size of the Datatype in bytes.
#### 3.3.3 Schema Validation

AmeByte Lite validates the Schema when `definepacket()` is called.

The following rules must be satisfied:

**Field Name Requirements**
- Field names must be strings.
- Field names cannot be empty.
- Field names cannot contain only whitespace.
- Field names must be unique within the same Schema.

Field name uniqueness is case-insensitive. For example, `Health` and `health` are considered duplicates within the same Schema.

However, the same field name can be used in different levels of a Nested Schema.

**Datatype Requirements**
Every field must reference a registered Datatype or contain another valid Schema.

Unknown Datatypes and invalid Datatype Modules will cause validation to fail.

**Nested Schema Requirements**
- Nested Schemas cannot be empty.
- The maximum nesting depth is 16 levels.
- Circular Schema references are not allowed.

**Packet Size Limit**
AmeByte Lite calculates the total size of the Packet based on the sizes of its Datatypes.

The maximum calculated Packet size is **64 KiB (65,536 bytes)**.

Schemas exceeding this limit will fail validation.

**Rate Limit Requirements**
When using the optional `rateLimit` configuration, both `capacity` and `refillRate` must be positive integers.

For example:
```lua
{
	capacity = 10,
	refillRate = 2,
}
```
Both values must be greater than zero and cannot be decimal numbers.
#### 3.3.4 Schema Sorting and Serialization

AmeByte Lite automatically sorts Schema fields alphabetically by their names before using them for serialization and deserialization.

This means the order in which fields are written in the original Lua table does not determine their serialization order.

For example, the following Schema:
```lua
{
	Speed = "float32",
	Health = "int16",
	IsAlive = "bool",
}
```
Will be sorted internally as:
```lua
{
	Health = "int16",
	IsAlive = "bool",
	Speed = "float32",
}
```
This sorting process also applies recursively to Nested Schemas.

**Important:** The Client and Server must use matching Packet Definitions, including field names, data types, and nested structures. Both sides must produce the same sorted Schema to ensure that data is serialized and deserialized correctly.

During serialization, AmeByte Lite writes each field into a buffer according to the sorted Schema and the corresponding Datatype implementation.

During deserialization, the buffer is read using the same Schema structure to reconstruct the original data table.

This process ensures that both sides interpret the Packet data consistently.

### 3.4 Sending Packets
AmeByte Lite provides three methods for sending Packets between the Client and Server.

Each method uses the Packet Definition created with `definepacket()` and automatically serializes the provided data into a buffer before sending it.

The available sending methods are:
- `send()` - Sends a Packet from the Client to the Server.
- `sendclient()` - Sends a Packet from the Server to a specific Client.
- `broadcast()` - Sends a Packet from the Server to all connected Clients.
#### 3.4.1 Client to Server

Use `send()` to send a Packet from the Client to the Server.

This method can only be called on the Client.

Example:
```lua
local Packets = require(path.to.Packets)

Packets.example1.send({
    ex1 = 100,
    ex2 = 25.5,
    ex3 = true,
})
```
The provided data is serialized according to the Packet's Schema and sent to the Server.
#### 3.4.2 Server to Client

Use `sendclient()` to send a Packet from Server to a specific Client.

This method requires a `Player` instance as its first argument, followed by the data to send.

Example:
```lua
local Packets = require(path.to.Packets)
local Players = game:GetService("Players")

local player = Players:GetPlayers()[1]

if player then
    Packets.example1.sendclient(player, {
        ex1 = 100,
        ex2 = 25.5,
        ex3 = true,
    })
end
```
The Packet will only be sent to the specified Player.

The target must be a valid `Player` instance currently inside the `Players` service.
#### 3.4.3 Server to All Clients

Use `broadcast()` to send a Packet from the Server to all connected Clients.

This method can only be called on the Server.

Example:

```lua
local Packets = require(path.to.Packets)

Packets.example1.broadcast({
    ex1 = 100,
    ex2 = 25.5,
    ex3 = true,
})
```
The Packet will be sent to all connected Clients using the corresponding RemoteEvent.
#### 3.4.4 Sending Data Requirements

When sending a Packet, the provided data must follow the structure defined in its Schema.

AmeByte Lite checks the provided data during serialization to ensure that it matches the Packet Definition.

The following requirements must be satisfied:
- The provided data must be a table.
- All required fields must be present.
- Unexpected fields are not allowed.
- Field names must match the Schema exactly, including capitalization.
- Nested Schema fields must contain tables with the correct structure.
- Each field value must pass the corresponding Datatype's validation.

If any requirement is not satisfied, serialization will fail and the Packet will not be sent.

**Important:** Always use the same Packet Definition on both the Client and Server to ensure that the serialized data is interpreted correctly.
