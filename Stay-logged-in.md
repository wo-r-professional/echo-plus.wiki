This feature accesses the API and creates a token that does not have an expiry time. This makes it impossible for Echo to time you out, preventing you from needing to log back in.

## How it works
> [!IMPORTANT]
> This feature locally saves your account details; no phishing is involved. You can view the source code if you feel unsafe about this feature.

As mentioned, it will retrieve your details and use the API to get a token that lasts forever. It then writes this token to storage and redirects you to your homepage.

```json
{
    "request": {
        "cmd": "login3",
        "expireseconds": "-1",
        "newsession": true,
        "password": ...,
        "username": ...,
    }
}
```