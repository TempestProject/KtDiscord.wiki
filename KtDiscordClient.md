The `KtDiscordClient` class is the main class of KtDiscord. This class contains all of the functions provided by KtDiscord.

**The `KtDiscordClient` class (currently) only exists on Kotlin/JVM.**

# Initialising

The `KtDiscordClient` class requires the following parameters:
* `applicationId`: The Discord Application ID
* `botToken`: The Discord Bot Token
* `publicKey`: The Discord Application public key

# Security and Authorisation

You must validate the request each time you receive an interaction. KtDiscord provides a helper function to do this:

```kotlin
KtDiscordClient(applicationId, botToken, publicKey).validateRequest(
    timestamp,
    body,
    signature
)
```

In the above example:
* `x-signature-timestamp` is the value of the requests `x-signature-timestamp` header
* `body` is the value of the requests body
* `signature` is the value of the requests `x-signature-ed25519` header

If validation is successful, the function will return `true`, otherwise it will return `false`.