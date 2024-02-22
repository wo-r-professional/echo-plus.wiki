This feature contains several smaller features that I deemed not important enough for a setting. While these features still contribute to the overall use of the extension, they do not affect or cause any noticeable changes.

## How they work
The first feature currently is `Change base target`, which changes the `<base>` element to have `target="_blank"`. This allows for links to always open in new tabs.
```html
<base id="proview-base-change" href="/" target="_blank">
```
<br>

The second feature currently is `Redirect on 404`. It checks if you are on the 404 page of Echo and instantly redirects you back to Echo.
```js
if (window.location.href.includes("404"))
    window.location.href = "/";
```
<br>

The third feature currently is `Un-disable disabled`. It looks for any element with `disabled=""`, and removes it.
```js
$("button[disabled], input[disabled], div:has(input[disabled]).mdc-text-field--disabled").removeAttr("disabled").removeClass("mdc-text-field--disabled");
```
<br>

The fourth feature currently is `Stayed logged in`. This is a predecessor from `Automatically login`. Instead of looking for inputs and such, it simply only looks for the username & password, then logs into `login3` replacing the `expireseconds` to `-1` causing it to be in a state of infinity.
```js
{
    "request": {
        cmd: "login3",
        expireseconds: "-1",
        newsession: true,
        password: ...,
        username: ...,
    }
}
```
