This page explain how other extensions can integrate with ff2mpv to launch videos in mpv player.

# Usage

In your extension you need to implement a call to [runtime.onMessageExternal](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessageExternal). The arguments to the function depends on the type of browser you are using.

You will need to use the appropriate **extension id** depending on the browser:

- firefox and forks of firefox like librewolf: `ff2mpv@yossarian.net`
- chromium and chromium based browesers: `ephjcajbkgplkjmelpglennepbpmdpjg`

# API

## Supported Messages

|    message    | description |
|---------------|-------------|
|  [`openVideo`](#openVideo)  | Send the provided url to mpv |

### openVideo

#### Interface

```typescript
{
  type: 'openVideo';
  url: string;
}
```

#### Fields

- `type`: Name of the type of request to ff2mpv
- `url`: Url of the resource to play with mpv

#### Responses

- On Success: `ok`
- On failure: `failure`

> [!NOTE]
> Failure message indicates that `ff2mpv` had issues communicating with the native backend. However mpv may fail silently.
> Similarly, a success response is not a guarantee that the video will play.

#### Samples

**Firefox**

```javascript
const response = await browser.runtime.sendMessage('ff2mpv@yossarian.net', { type: 'openVideo', url: 'https://someurl.com' });

if (response === 'ok') {
  // Do something on success
} else {
  // Notify failure
}
```

**Chromium**

```javascript
const callback = (response) => {
  if (response === 'ok') {
    // Do something on success
  } else {
    // Notify failure
  }
};

// NOTE: Latest MV3 extension can use the promise version of the function similar to firefox
chrome.runtime.sendMessage('ephjcajbkgplkjmelpglennepbpmdpjg', { type: 'openVideo', url: 'https://someurl.com' }, callback);
```

# MDN Reference Documentation

For additional information please refer to the official documentation

## Firefox

- [runtime.onMessageExternal](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessageExternal)
- [runtime.sendMessage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/sendMessage)

## Chrome

- [runtime.onMessageExternal](https://developer.chrome.com/docs/extensions/reference/api/runtime#event-onMessageExternal)
- [runtime.sendMessage](https://developer.chrome.com/docs/extensions/reference/api/runtime#method-sendMessage)