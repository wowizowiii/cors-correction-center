# CORS Correction Center

Game not starting? That's thanks to our good old friend, **[CORS Missing Allow Origin](https://developer.mozilla.org/docs/Web/HTTP/Guides/CORS/Errors/CORSMissingAllowOrigin)**.  
Fear not, however: WE'RE CCC! We'll set you back on track in no time!

[![Download for Chrome](.github/badges/chrome.png)](https://chromewebstore.google.com/detail/cors-correction-center/mfflobipnocccebdekanhmpgnnecodfk)
[![Download for Firefox](.github/badges/firefox.png)](https://addons.mozilla.org/firefox/addon/cors-correction-center/)

## Why?

The gist of it is:
- The mini-game's assets are hosted on a separate server
- Your browser asks the server if the mini-game page is allowed to use those assets
- The server remains silent
- The browser refuses to load the assets, in case you're on a malicious page

CORS is a great thing, though it can be a bit frustrating when misconfigured.

## How?

The extension tells the browser that it's safe to load the assets.  
It affects as few things as possible to keep things secure.

### you got specifics on your phone?

This simple extension adds the `Access-Control-Allow-Origin` header to responses from `nxm-clw-cdn.dn.nexoncdn.co.kr`, the CDN hosting the mini-game assets. It is narrow in its scope, only applying to requests from `bluearchive.nexon.com`, the front-facing site for the mini-games, and only to the minimum amount of resource types for the assets (`font`, `image`, `XHR`). It really is that easy.
