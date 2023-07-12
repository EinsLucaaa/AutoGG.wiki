### Developer Guide

As a developer it is possible to make your own server compatible with the addon, this works with the [LabyModProtocol](https://docs.labymod.net/pages/server/protocol/protocol/) class.

The method must be as follows:

```java
        JsonArray array = new JsonArray();
        LabyModProtocol.sendLabyModMessage(player, "autogg", array);

```