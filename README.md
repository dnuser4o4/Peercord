# PeerCord
Is a P2P decentralized chat app with Discord-like features for talking with friends.

# Idea
Plan is for it to be able to connect to friends over internet and send messages without central server.

It should be P2P or direct for connecting to have 1 on 1 chat.

Clients would only have function of receiving and sending messages. Only recent messages will be shown and stored in memory.

There will also be self hosted nodes which store chats and let clients read or fetch chats from it. This would allow users to save their chats and be able to read them any time.

### Groups
For group chats, it should work by making mesh network of clients or nodes in that group.

It would function like normal 1 on 1 chat except it has multiple receiving ends.

Nodes could also allow other members of group to read and fetch chat from them, no matter whose node it is.

### The server
Server should centralize peers and allow them to chat in one place. All messages will be stored on server and can be read or fetched by users.

Servers should have some kind of authentication so not anyone can access them.

Server should not route or be a bottleneck in conversation, it should only be used for storing chat and connecting peers together.

Can also be addressed as "Big Node".

## In short

**1 on 1** can be initiated just by sending message to **specific IP address or however clients will identify**.

**Groups** would do the same except will be connected in **mesh**.

**Servers** will be central point for connecting and storing chat **with authentication**.

**Nodes** just store chat. Should be user hosted for **personal** use.

# License

PeerCord is licensed under the **GNU AGPLv3**.

See the [LICENSE](./LICENSE) file for full details.