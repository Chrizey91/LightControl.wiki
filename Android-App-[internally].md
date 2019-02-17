# Communicator
Inside the package *communcication* you will find a bunch of classes, that handle the communication between the app and the ESP firmware. There are two distinct ways of communication.
* TCP (can be encrypted)
* UDP (cannot be encrypted)

The following image will give you a glimps at how all those classes play together:
![Communicator workflow](https://github.com/Chrizey91/LightControl/blob/master/Sketches/CommunicatorWorkFlow.png)

The only classes that should be used outsite of the communications package are the `Communicator` and the `CommunicationFactory` classes.

## Creating a communicator
Let's say, you want to communicat over TCP or UDP (this does not only work with the ESP firmware, but in theory should also work with any other device that offers TCP/UCP communication).

First, you need to create a communicator. As the name suggests, the Factory is able to create the actual TCP (`createReliableButSlowCommunicator`)/UDP (`createUnreliableButFastCommunicator`) communicator for you.

```Java
// Encrypted TCP-communicator
Communicator communicator = CommunicationsFactory.createReliableButSlowCommunicator(CONTEXT, IP, PORT, true);
// Unencrypted TCP-communicator
Communicator communicator = CommunicationsFactory.createReliableButSlowCommunicator(CONTEXT, IP, PORT, true);
// Unencrypted UDP-communicator
Communicator communicator = CommunicationsFactory.createUnreliableButFastCommunicator(CONTEXT, IP, PORT);
```
