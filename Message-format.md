## Bifrost messages
Bifrost's message format is designed to be easily extendable, data agnostic, and cross platform. Here's a table:

|Name|Offset|Length|Description|
|---|---|---|---|
|Magic number|0|4|The Bifrost protocol magic number, which is 5 at the moment.|
|Type|4|1|The [message type](#message-types), which is a single byte.|
|Subtype|5|1|The message subtype, which is a single byte.|
|Data store|6|variable|The message [data store](#bifrost-data-store).|

## Bifrost data store
Bifrost's unique data store format enables applications to forget about low-level byte manipulation and provides an easy way to group data based on strings.

### Data store format
|Name|Offset|Length|Description|
|---|---|---|---|
|Entry count|0|4|The amount of entries in this data store.|
|Data entries|4|_variable_|_Entry count_ [data chunks](#data-chunk), concatenated.|

### Data chunk
|Name|Offset|Length|Description|
|---|---|---|---|
|Tag length|0|4|Length of the chunk tag in bytes.|
|Tag|4|tag length|UTF-8 bytes describing this chunk.|
|Data length|4 + tag length|4|Chunk data length in bytes.|
|Data|8 + tag length|data length|The chunk data.|

## Message types
Message types are defined in [Message.cs](https://github.com/hexafluoride/Bifrost/blob/master/Bifrost/Message.cs). Here's a table explaining their purpose and value:

|Name|Value|Description|
|---|---|---|
|Reserved|0x00|Reserved is not to be used by any application.|
|Control|0x01|To be used internally for data flow.|
|Data|0x02|Used when the [message](#data-message) has a data payload.|
|Heartbeat|0x03|Used by heartbeats for connection health.|
|AuthRequest|0xFD|Used by the [authentication request message](#authentication-request-message).|
|AuthResponse|0xFE|Used by the [authentication response message](#authentication-response-message).|
|AuthFinalize|0xFF|Used by the authentication finalize message. Currently unused.|

### Authentication request message
|Tag|Contents|
|---|---|
|`ecdh_public_key`|The ECDH public key used for key exchange. The last 8 bytes have the same value as `timestamp`.|
|`ecdh_signature`|`ecdh_public_key` signed by the party's RSA keypair for authentication.|
|`rsa_public_key`|The RSA public key provided for authentication.|
|`rsa_signature`|The RSA signature provided for authentication.|
|`timestamp`|Milliseconds since Unix epoch.|

### Authentication response message
|Tag|Contents|
|---|---|
|`ecdh_public_key`|The ECDH public key used for key exchange. The last 8 bytes have the same value as `timestamp`.|
|`ecdh_signature`|`ecdh_public_key` signed by the party's RSA keypair for authentication.|
|`rsa_public_key`|The RSA public key provided for authentication.|
|`rsa_signature`|The RSA signature provided for authentication.|
|`shared_salt`|A shared salt value used for HKDF.|
|`shared_salt_signature`|The shared salt signed by the party's RSA keypair for authentication.|
|`timestamp`|Milliseconds since Unix epoch.|

### Data message
|Tag|Contents|
|---|---|
|`data`|The data payload.|
|`checksum`|MD5 hash of the data field, used for integrity checks.|