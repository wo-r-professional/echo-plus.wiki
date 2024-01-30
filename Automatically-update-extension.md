## What is this feature?
This feature determines when the extension needs to be updated. It prevents the user from needing to constantly check the extension repository for changes, since publishing this extension to most places that support that are costly.

## How it works
> [!NOTE]
> This example is showcased in Firefox; the alert prompt may not always appear like this.

When the extension needs to be updated, it will prompt a Confirm Alert with 2 choices: `OK` or `Cancel`.

If you click `OK`, it will redirect you to [here](https://github.com/wo-r/proview-for-echo/releases) (not to the Releases page specifically, but actually to the tag version). Then you can simply re-download the extension, and unload it into your browser to use again. Also, don't worry about your settings, by the way; anything you've configured will be carried over to the new version.

![image(1)](https://github.com/wo-r/proview-for-echo/assets/78428114/a0d1f42d-4848-44d2-b783-2ef2c11a77d1)

<br>

If you click `Cancel`, then it will simply load the website and continue functioning normally. However, it will always request you to update every time you refresh the page.

![image(2)](https://github.com/wo-r/proview-for-echo/assets/78428114/b8ea9320-424c-48dd-8781-b56132ced7c3)