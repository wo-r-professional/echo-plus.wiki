This feature allows the use of custom profile links.

## How it works
Using the api, this will upload a string to `$value`, and then post that to the account. This allows the use of (.gif), and other links. Its a great feature since Echo normally uploads it first causing it to be static, then uses that new static image.

```js
{
    "requests": {
        "user": {
            "data": {
                "$value": ...
            }
        }
    }
}
```