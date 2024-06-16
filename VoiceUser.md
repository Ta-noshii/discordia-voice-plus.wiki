Represents a user in a VoiceUserMap.

*Instances of this class should not be constructed by users.*

## Properties

| Name | Type | Description |
|-|-|-|
| audioSSRC | number | The user's audio SSRC. |
| connection | [[VoiceConnection]] | The voice connection. |
| decoder? | OpusDecoder | The user's Opus decoder. |
| flags | number | The user's flags. |
| id | string | The user's ID. |
| lastSequence? | number | The last sequence number received. |
| map | [[VoiceUserMap]] | The map the user is in. |
| member | Member | The member object. |
| platform? | number/nil | Corresponds to enums.platformType. |
| speaking | boolean | Whether the user is speaking. |
| subscribed | boolean | Whether the user is subscribed to the audio stream. |
| user | User | The user object. |
| videoSSRC? | number | The user's video SSRC. |

## Methods

### disconnect()

Disconnects the user from the map.

If you're looking to disconnect a user from the channel, use `Member:setVoiceChannel(nil)`.

*This method only operates on data in memory.*

**Returns:** boolean, string/nil

----

### setSpeaking(ssrc)

| Parameter | Type | Optional |
|-|-|:-:|
| ssrc | number | ✔ |

Sets the user's speaking status.

*This method only operates on data in memory.*

**Returns:** 

----

### subscribe()

Subscribes to the user's audio stream.

*This method only operates on data in memory.*

**Returns:** boolean

----

### unsubscribe()

Unsubscribes from the user's audio stream.

*This method only operates on data in memory.*

**Returns:** boolean

----

