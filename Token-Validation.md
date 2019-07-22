### Server

```java
public String authentication(
  String body, 
  String ip, 
  String device, 
  ReturnDataFunction<String, String, String> callback) throws Exception
```

Body: Request body, you need to pass the complete body.

IP: Request ip, suggest to use `HttpServletRequest#getRemoteAddr` to get ip.

Device: Request device, suggest to use `HttpServletRequest#getHeader("User-Agent")` to get device.

Callback: System callback for user functions (ex. User Information management).

Returns response body data.



### Client

```java
public String interactAuthentication(
  String url,
  String user_json,
  PublicKey Tpub,
  PublicKey Spub,
  byte[] token,
  int nonce,
  PrivateKey Cpri,
  String ua) throws Exception

```

URL: Server url

User Json: user passphrase to register/login

Tpub: PKI service public key

Spub: Server public key

Token: User token

Nonce: Token correspond nonce (add 1 for each request)

Cpri: Client private key

UA: User agent string

Return json.

```json
{
  "data": "payload (user data)",
  "check" : "0:success/1:timestamp error/2:Authentication failed",
  "message": "0:success/1:timestamp error/2:Authentication failed"
}
```
