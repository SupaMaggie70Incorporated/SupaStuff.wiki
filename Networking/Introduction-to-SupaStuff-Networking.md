# Introduction to SupaStuff.Net

SupaStuff.Net is where the bulk of code so far in this library lives.
It uses reflection to find classes which are packets, and saves them, so that defining a packet is super easy.
Using it is also pretty easy.
If you are more interested in how it works, you can check that out [Here](How-it-works)

# THIS IS WORK IN PROGRESS. IF YOU FIND ANY BUGS, PLEASE REPORT THEM ON THE GITHUB ISSUE TRACKER

# Using it

## Before you start a client or server, you must first call `SupaStuff.Net.NetMain.Init()`. This tells SupaStuff to find all packets you have defined.

If you are using Unity, I HIGHLY recommend you use the `SupaStuff.Unity.ServerInstance` and `SupaStuff.Unity.ClientInstance` Monobehaviours, and include both in your scene, even if you are only hosting a client or server at the time.

## Packets(General)

Notes:
* C2S Means Client-To-Server, so a packet that the client sends to run on a server.
* S2C Means the opposite: Server-To-Client, a packet that the server sends to run on one or multiple clients.

To define a new packet, I recommend you copy the following class: _Github doesn't like long code sections sorry_


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using SupaStuff.Net.Packets;
using SupaStuff.Net.ServerSide;

namespace ExamplePacket
{
    [APacket([A RANDOM NUMBER], true)]
    public class ExamplePacket : Packet
    {
        protected override byte[] Bytify()
        {
            return new byte[0];
        }
        public override void Execute(IClientConnection sender)
        {
            Console.WriteLine("S2C packet recieved!");
        }
        public ExamplePacket(byte[] bytes)
        {
        }
        public ExamplePacket()
        {
        }
        public bool IsAllowedSize(int size) {

        }
    }
}



Lets walk through this step by step. First of all, the using statements:

`
using SupaStuff.Net.Packets;
using SupaStuff.Net.ServerSide;
`
You MUST include the Packets and ServerSide, whether your packet is C2S or S2C.
The namespace doesn't matter.

`
[APacket([A RANDOM NUMBER], true)]
public class ExamplePacket : Packet
`

The APacket attribute tells SupaStuff this is a packet it should listen for. The number I called [A RANDOM NUMBER] should be random. You will never encounter this number again, and trying to number them from 0 and up can only cause headaches.
If your packet is C2S, the boolean should be false. If it is S2C, it should be true, like above.
All packets must inherit from the class Packet.

`protected override byte[] Bytify()
{
    return new byte[0];
}`

`public override void Execute(IClientConnection sender)
{
    Console.WriteLine("S2C packet recieved!");
}`

`public ExamplePacket2(byte[] bytes)
{
}`

`public ExamplePacket2()
{
}`

`public bool IsAllowedSize(int size) {

}`
First of all, the `Bytify` function is how the packet is converted into bytes to be sent. I recommend you take a look at the `System.BitConverter` class to see how different types can be converted.

Next up, the `Execute` function. It must have the IClientConnection argument, even if the packet is S2C. If it is S2C, this argument will simply be null.
IClientConnection is very similar to ClientConnection, but is missing some functionality. If you need that functionality, you can use `sender as ClientConnection<T>` to convert it.
All of the code should be run in `Execute()`.

After that, we have the mandatory constructor that takes a byte[] as input. This is how to bytes sent from `Bytify()` are reconstructed. You should not have any code other than reconstructing the packet here. Everything else goes in `Execute()`

Next, the optional constructor. You don't need this, but if you want to make a new packet to send without pretending you are recieving one, this is important.

Lastly, the IsAllowedSize is also optional, although I highly recommend you add it. If other side sends a packet that is way to big or the wrong size, it will disconnect them without waiting to recieve the packet first.
If even one of your packets doesn't include this, it would be possible for a malicious person to send you a lot of data really fast, with no easy way to prevent it.


And that's it! That's how you define a new packet!


## Server(Unity)

If you are using Unity, I HIGHLY recommend you use the `SupaStuff.Unity.ServerInstance` Monobehaviour, or at least inherit from it. It has functions for setting up servers, and automatically puts itself in DontDestroyOnLoad().
While you could write all of this yourself, I don't think you should.

Once you have a GameObject in your scene with this script on it(don't worry, there can never be more than one of these at a time), you can call `InitializeDedicated()` or `InitializeLocal()`.

`InitializeDedicated()` creates a dedicated server with no local client attached to it by default, where `InitializeLocal()` creates a server with a connection already established.
`InitializeLocal()` also sets up `ClientInstance`, so make sure you already have that in your scene as well.

Both of these functions take the 3 arguments maxConnections(int), port(int), password(byte[])

You can set the password to anything, and clients will only be able to connect when they have the correct password. maxConnections is the maximum number of concurrent connections. Port is the port to host the server on.

The server does not start listening until you tell it to. Use `server.StartListening()` and `server.StopListening()` to allow new connections. These will not affect clients already connected.

Once your server is setup, you can use some events such as
* `OnClientConnected`: Called whenever a client connects and is accepted. Use this if you want to force authentication or setup your client's data

When you define a `Server<T>`, every client connection will have a field T in it, called `Data`. This is for storing client specific information, such as the client's ID and team.

To get all clients in a server, use `server.connections`. It is a list of `ClientConnection<T>`s. 

To send a packet to a client, use `connection.SendPacket(packet)`.

To send a packet to all clients, use `server.SendToAll()`.

Other functions you may need can be found in the source, or through looking at the `Server<T>` or `ClientConnection<T>` intellisense.

IF YOU WANT TO CLOSE A SERVER, USE `server.Dispose()`.


## Client(Unity)

If you are using Unity, I HIGHLY recommend you use the `SupaStuff.Unity.ClientInstance` Monobehaviour, or at least inherit from it. It has functions for setting up clients, and automatically puts itself in DontDestroyOnLoad().

To create a client, use `ClientInstance.Initialize()`. This starts the client and connects it to the server specified.

Once a client is created, it will automatically try to connect the server specified in an async action. It will wait 5 seconds before stopping. If it fails, it will close itself.

You can tell if it failed connecting or is not active by looking at `client.IsActive`. Note that this will be true from when it starts to either when it fails to connect or gets disconnected in another way.

The event for when it successfully connects is `OnConnected`. This will not be called if it fails to connect.

It works very similarly to the server's `ClientConnection` class.

Other functions you may need can be found in the source, or through looking at the `Client` intellisense.


IF YOU WANT TO CLOSE A CLIENT, USE `client.Dispose()`.

## Server(Non-Unity)

Almost the same as Unity Servers, except that when starting, use 

`server = new Server<T>(maxconnections, port, password)`.


## Client(Non-Unity)

Almost the same as Unity Clients, except that when starting, use
`client = new Client(ip, port, password)`.