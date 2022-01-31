# What does a message look like?
The source for a `NetworkMessage` can be found in `models/network_message.h`, but will be described in detail here. For our system, NetworkMessages are composed of three elements - a timestamp, its "tag" and a body of "data." The latter two elements are interpreted as strings inside of the `NetworkMessage` object, but the "data" can be used to carry any form of character-serializable data. The NetworkMessage class also contains a field to track the sender of the message, but that is not part of our messaging standard as that is managed already by the `painlessMesh` library.

## Timestamp
This is the network time recorded at the creation of the message.

## Tag
The `tag` should be seen as a filter for categories of messages. If you want to look at messages that only pertain to one set of logic/behaviors, then you just need to look at the "tags" associated with that. For example, all pairing messages have the prefix `pairing_` in their tag, followed by sub-behaviors. See the [full list](#what-are-our-known-message-tags--formats) at the bottom of the page.

## Data
The `data` section of the message can act as a catch-all for anything you'd like to send. Arguments, variables, whatever. You can even use sentinels/separators in there, or format it as a JSON document. Whatever you'd like. You are, however, recommended to try and minimize the amount of data you send in a message.

# Why do we need it?
Our use of the `painlessMesh` library eases our developmental burden a lot, but it doesn't do everything for us. Sending and receiving messages is the core of what we have to implement, and that effectively boils down to passing formatted strings back and forth between network nodes. Establishing a simple, light-weight, and flexible structure for our network allows us to progress with a common standard we can use through the entire project.

# How do we use it?
All messages should be sent through the `NetworkManager`, so it's recommended to see that documentation for more precise information. In short, however, you will encounter a `NetworkMessage` in two cases - outgoing and incoming.

## Incoming
An incoming `NetworkMessage` can typically be found by being passed as an argument of a network callback. It should contain the timestamp (when the message was sent), the sender (who sent it), the tag, and its data. Any of these members can be fetched using the appropriate getter function.

## Outgoing
An outgoing `NetworkMessage` is created via the `NetworkMessage(String outTag, String outData, uint32_t currentTime)` constructor - pass it the tag, the data you'd like to send, and the current mesh time (fetched via `mesh.getNodeTime()`). You can update or manipulate it as necessary, but pass it to the `NetworkManager` to have it sent to the network.

# What are our known message tags?
We don't have a full tag description written yet, but this table below will be updated with information as we develop our system further.
| Tag | Description | Typical Data |
| :- | :- | :- |
| PAIR_REQUEST  | A target broadcasts this to the network when it is hit by a laser in pairing mode. | N/A |
| PAIR_REJECT   | Sent by the controller to a specific target when its pairing request fails.        | Reason |
| PAIR_ACCEPTED | Sent by the controller to a specific target when its pairing request passes.       | Network Information |
| PAIR_COMPLETE | Broadcasted by the controller when the user exits the pairing mode.                | N/A |
| TARGET_HIT    | Sent by a target to the controller when the target detects a laser hit.            | N/A |
| TARGET_IGNITE | Sent by the controller to a specific target, "turning on" the target.              | Effect Code |
| TARGET_EXTINGUISH | Sent by the controller to a specific target, "turning off" that target.        | Effect Code |
| GAME_START    | Broadcast by the controller to the whole network, signaling the start of gameplay. | Start Time |
| GAME_END      | Broadcast by the controller to the whole network, signaling the end of gameplay.   | N/A |