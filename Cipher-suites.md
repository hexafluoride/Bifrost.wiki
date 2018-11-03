Since version 0.3, Bifrost has been able to negotiate cipher suites.

## What is a cipher suite?

A cipher suite is a combination of a cipher, a key exchange, and a MAC. A list of available-by-default "sane suites" follows:

| Cipher   | Key exchange | MAC                 |
|----------|--------------|---------------------|
| AES-GCM  | ECDH         | identity MAC (none) |
| AES-CBC  | ECDH         | HMAC-SHA256         |
| ChaCha20 | ECDH         | HMAC-SHA256         |

It is possible to combine primitives in other ways, such as pairing ChaCha20 with an identity MAC, but this doesn't provide adequate protection against oracle attacks. AES-GCM is paired with an identity MAC because it is an AEAD cipher mode.

The MAC portion of the message is produced with an encrypt-then-MAC construct for oracle attack resistance.

## Specifying allowed/desired cipher suites in code

Your application can configure which cipher suites are allowed in a multitude of ways. The priority that Bifrost follows is as follows:

* A `List<CipherSuiteIdentifier>` passed to PerformHandshake
* The AllowedSuites field of an EncryptedLink
* The list of sane suites specified above (fallback)

The specified list must be ordered from the most wanted cipher suite to the least wanted.