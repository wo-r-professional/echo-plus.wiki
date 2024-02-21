This features allows you to completely change your account details.

## How it works
Using the api, this will upload several things including (`firstname`, `lastname`, `username`, and `email`), then post that to the account.

```js
{
    "requests": {
        "user": {
            "firstname": ...,
            "lastname": ...,
            "username": ...,
            "email": ...
        }
    }
}
```