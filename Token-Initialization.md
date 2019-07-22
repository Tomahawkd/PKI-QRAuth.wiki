### Server

```java
public String acceptInitializeAuthenticationMessage(
  String body, 
  String ip, 
  String device, 
  ThrowableFunction<String, Message<String>> callback, 
  OnError onerror) throws Exception
```

Body: Request body, you need to pass the complete body.

IP: Request ip, suggest to use `HttpServletRequest#getRemoteAddr` to get ip.

Device: Request device, suggest to use `HttpServletRequest#getHeader("User-Agent")` to get device.

Callback: System callback for user passphrase login/register, return Message including userTag (for pki service to identify user) or -1 for not found/error, and string for status message.

OnError: Callback for pki service token initialization met error.

Returns response body data.



### Client

```java
public String initalizeAuthentication(
  String url,
  String user_json, 
  PublicKey Tpub,
  PublicKey Spub,
  String ua) throws Exception
```

URL: Server url

User Json: user passphrase to register/login

Tpub: PKI service public key

Spub: Server public key

UA: User agent string

Return json.

```json
{
  "nonce": "nonce integer",
  "Token": "token message",
  "Cpri": "Private key of Client",
  "Cpub": "Public key of Client",
  "check": "0:success/1:timestamp error/2:Authentication failed",
  "message": "succuess/timestamp error/Authentication failed"
}
```

