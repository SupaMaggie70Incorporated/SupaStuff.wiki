# Introduction to SupaStuff.Net

SupaStuff.Net is where the bulk of code so far in this library lives.
It uses reflection to find classes which are packets, and saves them, so that defining a packet is super easy.
Using it is also pretty easy.
If you are more interested in how it works, you can check that out [Here](How-it-works)

# Using it

If you are using Unity, I HIGHLY recommend you use the `SupaStuff.Unity.ServerInstance` and `SupaStuff.Unity.ClientInstance` Monobehaviours, and include both in your scene, even if you are only hosting a client or server at the time.

## Server(Unity)

If you are using Unity, I HIGHLY recommend you use the `SupaStuff.Unity.ServerInstance` Monobehaviour, or at least inherit from it. It has functions for setting up servers, and automatically puts itself in DontDestroyOnLoad().
While you could write all of this yourself, I don't think you should.

Once you have a GameObject in your scene with this script on it(don't worry, there can never be more than one of these at a time), you can call `InitializeDedicated()` or `InitializeLocal()`.

`InitializeDedicated()` creates a dedicated server with no local client attached to it by default, where `InitializeLocal()` creates a server with a connection already established.
`InitializeLocal()` also sets up `ClientInstance`, so make sure you already have that in your scene as well.

Once your server is setup, you can use some events such as
* `OnClientConnected`: Called whenever a client connects and is accepted. Use this if you want to force authentication or setup your client's data

When you define a `Server<T>`, every client connection will have a field T in it, called `Data`. This is for storing client specific information, such as the client's ID and team.




## Client(Unity)



## Server(Non-Unity)




## Client(Non-Unity)