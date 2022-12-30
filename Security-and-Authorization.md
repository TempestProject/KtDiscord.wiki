You must validate the request each time you receive an interaction. DiscordKt provides a helper function to do this:

```kotlin
DiscordKtClient().validateRequest(
    timestamp,
    body,
    publicKey
)
```

In the above example:
* `x-signature-timestamp` is the value of the requests `x-signature-timestamp` header
* `body` is the value of the requests body
* `publicKey` is the value of the requests `x-signature-ed25519` header

If validation is successful, the function will return `true`, otherwise it will return `false`.
