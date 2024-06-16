#### *extends Container, Emitter, Iterable*

Represents a map of users in a voice channel.

*Instances of this class should not be constructed by users.*

## Properties

| Name | Type | Description |
|-|-|-|
| channel | VoiceChannel | The voice channel. |
| connection | [[VoiceConnection]] | The voice connection. |
| id | string | The channel's ID. |
| me | [[VoiceUser]] | The client's user in the channel. |

## Methods

### disconnect(user)

| Parameter | Type |
|-|-|
| user | VoiceUser/table/string |

Removes a user from the map.

If you're looking to disconnect a user from the channel, use `Member:setVoiceChannel(nil)`.

*This method only operates on data in memory.*

**Returns:** boolean, string/nil

----

### subscribe(userIdOrAudioSSRC)

| Parameter | Type |
|-|-|
| userIdOrAudioSSRC | string/number |

Subscribes to a user in the map to start processing their audio stream.

*This method only operates on data in memory.*

**Returns:** [[VoiceUser]]/nil, string/nil

----

### unsubscribe(userIdOrAudioSSRC)

| Parameter | Type |
|-|-|
| userIdOrAudioSSRC | string/number |

Unsubscribes from a user in the map to stop processing their audio stream.

*This method only operates on data in memory.*

**Returns:** [[VoiceUser]]/nil, string/nil

----

