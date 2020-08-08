### Chromium-based browsers:
1) Open Midnight Lizard settings popup
2) Right click and choose "Inspect"
3) Go to "Console" tab, paste the following code and press Enter:
```js
const cp = copy, cr = new Chrome.ChromePromise(),
      sync = JSON.stringify(await cr.storage.sync.get(null)),
      local = JSON.stringify(await cr.storage.local.get(null));
cp(`chrome.storage.sync.set(${sync});
    chrome.storage.local.set(${local});`);
```
4) Now your clipboard contains all the settings. You can paste it somewhere to transfer to another machine.
5) In another browser open Midnight Lizard settings popup
6) Right click and choose "Inspect"
7) Go to "Console" tab, paste the code that was in clipboard and press Enter. This will override the existing settings!

### Firefox:
1) Go to [`about:debugging#/runtime/this-firefox`](about:debugging#/runtime/this-firefox)
2) Find Midnight Lizard and press Inspect
3) Go to "Console" tab, paste the following code and press Enter:
```js
const cp = copy, cr = new Chrome.ChromePromise(),
      sync = JSON.stringify(await cr.storage.sync.get(null)),
      local = JSON.stringify(await cr.storage.local.get(null));
cp(`chrome.storage.sync.set(${sync});
    chrome.storage.local.set(${local});`);
```
4) Now your clipboard contains all the settings. You can paste it somewhere to transfer to another machine.
5) In another browser open [`about:debugging#/runtime/this-firefox`](about:debugging#/runtime/this-firefox)
6) Find Midnight Lizard and press Inspect
7) Go to "Console" tab, paste the code that was in clipboard and press Enter. This will override the existing settings!