# Communicator
Inside the package *communcication* you will find a bunch of classes, that handle the communication between the app and the ESP firmware. There are two distinct ways of communication.
* TCP (can be encrypted)
* UDP (cannot be encrypted)

The following image will give you a glimps at how all those classes play together. If you want to no more in depth how they work, please skip to the advanced section:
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
From here on, each communicator works the same. The reason for that is that in general, now you are simply sending and receiving messages.

## Communicating
Communication via TCP and/or UDP is not allowed to be on the main-thread by the android API. It will crash when you try to. Luckely, when you are using the this communications API, you won't have to think about it in any way, as everything will be handled for you.

With your communicator created, you can set up the communications pipeline. Let's say you want to send a message testing if the receiver is available (mesage will be `"PING"`). Then, we wait for an answer of the receiver, telling us, that it is available (message will be `"HELLO"`). When the answer is received, we want to send send another message, which could be a password or something completely different ("COOL, I FOUND YOU").

```Java
// This needs to be created first as TCP or UDP communicator
Communicator communicator;
communicator.sendMessage("PING");
communicator.receiveAnswer(new Communicator.OnReceiveAnswerListener() {
                @Override
                public void onReceiveAnswer(String answer) {
                    if (answer.contains("HELLO")) {
                        communicator.sendMessage("COOL I FOUND YOU");
                    }
                }
            });
```

Executing this code won't do anything. You now simply set up the pipeline without starting it. By running the following line, you will execute the pipeline:
```Java
communicator.execute();
```
Now, the pipeline will be executed. Internally, a thread is created executing a TCP or UDP connection, recpectively. The cool thing about this pipeline is that you could even execute it another time bu calling the `execute()` command again.

# Advanced
If you are interested in how exactly all the classes inside the communication package play together, please read on.

There are three distinct super-classes:
1. Communicator
2. BaseIpAsyncTask
3. DataPackage

## BaseIpAsyncTask
The `BaseIpAsyncTask`-class implements the `Runnable` interface and hence, is used to run on a different thread. The two classes deriving from it are the `TcpAsyncTask` and the `UdpAsyncTask`, which handle TCP and UDP connections, respectively.

