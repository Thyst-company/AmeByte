### 2.1 Requirements

Before installing AmeByte Lite, make sure you have the following:
- **Roblox Studio** - Required to access and manage your game project.
- **Basic Luau Knowledge** - You should understand basic Luau concepts, including variables, functions, tables, and ModuleScripts.
- **Server and Client Scripts** - AmeByte Lite requires both server-side and client-side scripts to initialize and attach the networking system.

**Important**: AmeByte Lite must be installed in `ReplicatedStorage` so that both the server and client can access its modules.

### 2.2 Manual Installation

Follow these steps to install AmeByte Lite manually:

**Step 1 - Create a Folder**
Open Roblox Studio and navigate to `ReplicatedStorage`.
Create a new Folder named `Packet`.

**Step 2 - Add the AmeByte Lite Files**
Place all AmeByte Lite files inside the Packet folder.
Make sure that the folder structure matches the following:

```structure
ReplicatedStorage
└── Packet/
    ├── Datatypes/
    │   ├── bool
    │   ├── float32
    │   ├── int16
    │   ├── int32
    │   ├── int8
    │   ├── uint16
    │   ├── uint32
    │   └── uint8
    │
    ├── Ratelimiter/
    │   └── TokenBucket
    │
    ├── ByteNet
    └── Packets
```

**Step 3 - Verify the Installation**
Make sure all files are placed in the correct locations and that their names match the folder structure shown above.

**Note:** Do not rename the `Datatypes` or `Ratelimiter` folder, as AmeByte Lite uses these names to locate its dependencies.

### 2.3 Roblox Model Installation

AmeByte Lite can also be installed using provided Roblox Model (`.rbxm`) file by following these steps:

**Step 1 - Insert the Model**
Open your Roblox Studio project and locate the provided AmeByte Lite `.rbxm` file.
Insert the model into your game.

**Step 2 - Move the Packet Folder**
Move the `Packet` folder into `ReplicatedStorage`.

**Step 3 - Verify the Installation**
Make sure the `Packet` folder is inside `ReplicatedStorage` and that all required files are present.

Your Explorer should look like this:
```structure
ReplicatedStorage
└── Packet
    ├── Datatypes
    ├── Ratelimiter
    ├── ByteNet
    └── Packets
```

**Note:** Ensure `Packet` is inside `ReplicatedStorage`, `Datatypes` contains all datatype modules, and `Ratelimiter` contains the `TokenBucket` module.

### 2.4 Project Structure

AmeByte Lite consists of several modules and folders, each serving a specific purpose.

| File/Folder | Description                                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Packet      | Main folder containing all AmeByte Lite modules.                                                                                                  |
| Datatypes   | Contains the built-in datatype modules used by AmeByte Lite to validate packet data and handle serialization and deserialization through buffers. |
| Ratelimiter | Contains modules used to manage packet rate limiting.                                                                                             |
| TokenBucket | Implements the Token Bucket algorithm used by ByteNet to limit incoming packet requests.                                                          |
| ByteNet     | Core module responsible for packet registration, serialization, deserialization, and network communication.                                       |
| Packets     | Example module containing predefined packet registrations.                                                                                        |

**Note:** The Packets module is provided as an example. You can modify it, remove it, or create your own modules to register packets.

### 2.5 Initialization
#### 2.5.1 Initialization Requirements

Before using AmeByte Lite, both the server and each client must initialize and attach the networking system.

AmeByte Lite provides two functions for this process:

| Function           | Description                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| `ByteNet.init()`   | Initializes AmeByte Lite, creates or retrieves RemoteEvents, and loads all datatype modules.         |
| `ByteNet.attach()` | Connects the RemoteEvents to the packet handlers, allowing AmeByte Lite to receive incoming packets. |

**Important:**
- Both functions must be called at least once on the server and each client.
- `init()` must be called before registering packets.
- `attach()` must be called after initialization and packet registration.
- `attach()` should only be called once per environment.
- All packet definitions must be registered before communication begins.
- The server and client must use matching packet definitions.

#### 2.5.2 Server Setup

Create a Script inside `ServerScriptService` and add the following code:
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local folder = ReplicatedStorage:WaitForChild("Packet")
local ByteNet = require(folder.ByteNet)

-- Initialize and register packets
ByteNet.init()
local Packets = require(folder.Packets)

-- Start receiving packets
ByteNet.attach()
```
The server must initialize AmeByte Lite and register all packet definitions before attaching the networking system.

**Note:** The `Packets` module also calls `ByteNet.init()`. Calling `init()` again is safe because AmeByte Lite prevents repeated initialization. This setup is provided as an example, so you can modify it to fit your project.
#### 2.5.3 Client Setup

Create a LocalScript inside `StarterPlayer.StarterPlayerScripts` and add the following code:
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local folder = ReplicatedStorage:WaitForChild("Packet")
local ByteNet = require(folder.ByteNet)

-- Initialize and register packets
ByteNet.init()
local Packets = require(folder.Packets)

-- Start receiving packets
ByteNet.attach()
```
Each client must initialize and attach AmeByte Lite independently.

The client will wait for the RemoteEvents created by the server during initialization.

**Note:** This is an example setup. You can modify the code to fit your project.

#### 2.5.4 Important Notes

- The server must initialize AmeByte Lite before clients can complete their initialization.
- Both server and client must register matching packet definitions.
- Register all packets before calling `ByteNet.attach()`. Do not add or modify packet definitions after the networking system has been attached.
- `ByteNet.attach()` must only be called once per environment. Calling it again will result in an error.
- If you use a custom packet module instead of Packets, make sure it registers all required packets before calling `ByteNet.attach()`.

### 2.6 Packet Registration Requirements
#### 2.6.1 Packet Registration

AmeByte Lite allows you to register packets using `ByteNet.definepacket()`.

You can register packets inside the provided `Packets` module or create your own ModuleScripts to organize your packet definitions.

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
        true
    ),
}
```
The `Packets` module is provided as an example. You are free to modify it or use your own packet registration modules.
#### 2.6.2 Matching Packet Definitions

The server and client must register matching packet definitions to communicate correctly.

Make sure that both environments use the same:
- **Packet Name** - The name used to identify the packet.
- **Schema** - The data structure and datatypes defined for the packet.
- **Reliability** - Whether the packet uses reliable or unreliable communication.

Mismatched packet definitions may prevent packets from being processed correctly.
#### 2.6.3 Registration Timing

All packet definitions should be registered on both the server and client before communication begins.
Avoid adding or changing packet definitions after the networking system has started receiving packets, as this may cause the server and client to have mismatched packet registrations.

We recommend registering all packets during the initial setup of your game.
