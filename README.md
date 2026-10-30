# BiDiB-Library.NetBiDiB

Extension of [`org.bidib.net.core`](../Core/README.md) (`org.bidib.Net.Core`) that adds the **netBiDiB** transport: connect to a BiDiB interface over the network, including the netBiDiB pairing handshake and a persistent list of trusted participants.

Package `org.bidib.net.netbidib`, assembly `org.bidib.Net.NetBiDiB`, .NET 10. It does not replace the core: you still work with `IBiDiBInterface`, nodes and messages from the core library. This package only adds a connection type (`InterfaceConnectionType.NetBiDiB`).

## Build and test

Open `BiDiB-Library.NetBiDiB.sln` or run from this folder:

```
dotnet build --configuration Debug
dotnet test
```

Debug builds reference the core project (`..\Core`), Release builds reference the `org.bidib.net.core` NuGet package.

## Getting started

### 1. Register

Register the core first, then the extension.

MS DI:

```csharp
services.AddLogging();
services.AddBiDiBCore();
services.AddNetBiDiB();   // netBiDiB controller factory, message processor/receiver, participants service
```

MEF: add the assemblies to the catalog as described in the core readme (`DirectoryCatalog(".", "org.bidib.*.dll")` finds `org.bidib.Net.NetBiDiB.dll` too) and provide an `ILoggerFactory`.

### 2. Configure

Use `NetBidibConfig` (ready to use) or implement `INetBiDiBConfig`, which extends the core `INetConfig`.

| Property | Meaning |
|---|---|
| `NetBiDiBHostAddress` / `NetBiDiBPortNumber` | Remote endpoint (also exposed as `NetworkHostAddress` / `NetworkPortNumber`) |
| `NetBiDiBClientId` | Hex string, written into the end of the local unique id. Use a stable value per installation: the pairing store file is named after it |
| `NetBiDiBPairingTimeout` | Seconds to wait for the pairing to be confirmed |
| `NetBiDiBPairingStoreDirectory` | Where trusted participants are stored. Default `%USERPROFILE%\.bidib\data\netBiDiB` |
| `ApplicationName` | Name announced to the remote (emitter) |
| `Username` | User name announced to the remote. Defaults to the machine's user domain name |
| `ClientRole` | `Interface` (default), `Node` or `Both` (`NetBiDiBClientRole`) |
| `ConnectionType` | `InterfaceConnectionType.NetBiDiB` (default in `NetBidibConfig`) |
| `ConnectionStrategyType` | `Default` or `ConnectOnly`, see the core readme |

### 3. Connect

```csharp
var bidib = provider.GetRequiredService<IBiDiBInterface>();
bidib.Initialize();
bidib.ConnectionStatusChanged += OnConnectionStatusChanged;

await bidib.ConnectAsync(new NetBidibConfig
{
    NetBiDiBHostAddress = "192.168.0.50",
    NetBiDiBPortNumber = 62875,      // adjust to your device
    NetBiDiBClientId = "0A0B0C",
    NetBiDiBPairingTimeout = 30,
    ApplicationName = "MyBiDiBApp",
    ClientRole = NetBiDiBClientRole.Interface
});
```

All other steps (receivers, sending messages, nodes) are exactly as in the core readme.

### 4. Handle pairing

Connecting to an unknown device requires pairing. While it is in progress, `ConnectionStatusChanged` delivers a `NetBiDiBConnectionStateInfo` (a `ConnectionStateInfo` subclass):

```csharp
void OnConnectionStatusChanged(object sender, ConnectionStateChangedEventArgs e)
{
    if (e.StateInfo is NetBiDiBConnectionStateInfo info &&
        (info.LocalState == NetBiDiBConnectionState.RequestPairing ||
         info.RemoteState == NetBiDiBConnectionState.RequestPairing))
    {
        // ask the user to confirm the pairing within info.Timeout seconds
        Console.WriteLine($"Pairing with {info.RemoteName} {info.RemoteIdString}");
        return;
    }

    if (!string.IsNullOrEmpty(e.StateInfo.Error)) { Console.WriteLine(e.StateInfo.Error); }
}
```
This state can be taken as indication that the remote is unknown and the user should be asked to confirm the pairing by pressing the pairing button on the device (e.g. IFNet). If the user declines, call `DisconnectAsync()`.
After a successful connect the remote is saved by `INetBiDiBParticipantsService` and is trusted on the next connect.

`NetBiDiBConnectionState` values: `Disconnected`, `SendSignature`, `WaitForId`, `RequestPairing`, `WaitForStatus`, `Paired`, `Unpaired`, `PairingRejected`, `ConnectedControlling`, `ConnectedUncontrolled`.

If the remote rejects the pairing, the state is `PairingRejected` with an error message. If nothing happens in time, the connection is closed with a timeout error.

### 5. Control

A netBiDiB connection is either controlling or uncontrolled (`ConnectedControlling` / `ConnectedUncontrolled`), which the core reports as `FullyConnected` / `PartiallyConnected`. `NetBiDiBConnectionStateInfo.HasGuestFunctions` tells whether the remote offers guest functions.

## Most important types

| Type | Role |
|---|---|
| `DependencyExtensions.AddNetBiDiB()` | DI registration |
| `INetBiDiBConfig` / `NetBidibConfig` | Connection settings |
| `NetBiDiBClientRole` | Role announced to the remote: `Interface`, `Node`, `Both` |
| `NetBiDiBConnectionStateInfo` | Connection state with local/remote netBiDiB state, remote id/name/address, pairing timeout |
| `NetBiDiBConnectionState` (core enum) | Steps of the netBiDiB handshake |
| `INetBiDiBParticipantsService` | Trusted participant store: `TrustedParticipants`, `AddOrUpdate`, `Initialize(config)` |
| `NetBiDiBParticipant` | A known remote (`ProductName`, `Uid`, `IsPaired`, `LastSeen`, ...) |
| `ConnectionControllerFactory`, `NetBiDiBController` | Create and run the socket connection for `InterfaceConnectionType.NetBiDiB` (used by the core, not called directly) |
| `INetBiDiBMessageProcessor`, `NetBiDiBMessageReceiver` | Internals: handshake state machine and netBiDiB-specific messages |

`NetBiDiBServerController` / `ServerControllerFactory` (`InterfaceConnectionType.NetBiDiBServer`) are in the sources but excluded from the build and not registered.
