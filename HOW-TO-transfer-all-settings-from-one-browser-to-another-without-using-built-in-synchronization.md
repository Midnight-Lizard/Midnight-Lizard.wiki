### Chromium-based browsers:
1) Open Midnight Lizard settings popup
2) Right click and choose "Inspect"
3) Go to "Console" tab, paste the following code and press Enter:
    - if you are using browser sync
    ```js
    chrome.storage.sync.get(null,data=>console.log(`chrome.storage.sync.set(${JSON.stringify(data)})`))
    ```
    - if you are **not** using browser sync
    ```js
    chrome.storage.local.get(null,data=>console.log(`chrome.storage.local.set(${JSON.stringify(data)})`))
    ```
4) Copy the results. You can paste it somewhere to transfer to another machine.
5) In another browser open Midnight Lizard settings popup
6) Right click and choose "Inspect"
7) Go to "Console" tab, paste the code that was in clipboard and press Enter. This will override the existing settings!

### Firefox:
1) Go to [`about:debugging#/runtime/this-firefox`](about:debugging#/runtime/this-firefox)
2) Find Midnight Lizard and press Inspect
3) Go to "Console" tab, paste the following code and press Enter:
    - if you are using browser sync
    ```js
    console.log(`browser.storage.sync.set(${JSON.stringify(await browser.storage.sync.get(null))})`)
    ```
    - if you are **not** using browser sync
    ```js
    console.log(`browser.storage.local.set(${JSON.stringify(await browser.storage.local.get(null))})`)
    ```
4) Copy the results. You can paste it somewhere to transfer to another machine.
5) In another browser open [`about:debugging#/runtime/this-firefox`](about:debugging#/runtime/this-firefox)
6) Find Midnight Lizard and press Inspect
7) Go to "Console" tab, paste the code that was in clipboard and press Enter. This will override the existing settings!