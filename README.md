# web-specs-for-frameworks
Web standard specifications/issues/ideas that may be of interest to maintainers of frontend JavaScript frameworks. This list includes emerging standards that are already implemented in a browser or two, as well as early-stage discussions that are not yet on an official standards track.

- [Declarative partial updates](https://github.com/WICG/declarative-partial-updates) encompasses [Interleaved HTML streaming (patching)](https://github.com/WICG/declarative-partial-updates/blob/main/patching-explainer.md) and [Declarative Route Matching](https://github.com/WICG/declarative-partial-updates/blob/main/route-matching-explainer.md)
- [Parse processing instructions in HTML](https://chromestatus.com/feature/6534495085920256) Shipping in Chrome.
- [Run scripts when setting HTML](https://chromestatus.com/feature/5157829096898560)
- [A way to stream content into an element: `streamHTML` and `streamHTMLUnsafe`](https://github.com/whatwg/html/issues/2142?timeline_page=1)
- [Dynamic markup revamp explainer](https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md) from Chrome
- [Out of order streaming](https://chromestatus.com/feature/5111042975465472). Landing in Chrome. Use `<template for>` and processing instruction ranges (`<?start>` and `<?end>` to update existing parts of the document without JS.

<hr/>

- [URLPatternList](https://github.com/whatwg/urlpattern/pull/166)
Can be used to match many URLPatterns at once. This new interface can be used to easily create URL routers with a large number of patterns, without compromising on performance.

## Templating & templating adjacent
- [The time is right for a DOM templating API](https://justinfagnani.com/2025/06/26/the-time-is-right-for-a-dom-templating-api/) blog post by Justin Fagnani
- [What should a native DOM templating API look like?](https://justinfagnani.com/2025/06/30/what-should-a-dom-templating-api-look-like/) blog post by Justin Fagnani
- [DOM templating API proposal](https://github.com/justinfagnani/dom-templating-api-proposal) from Justin Fagnani. Includes a [DOM Templating API Explainer](https://github.com/justinfagnani/dom-templating-api-proposal/blob/main/EXPLAINER.md) and a [DOM Scheduler API Explainer](https://github.com/justinfagnani/dom-templating-api-proposal/blob/main/DOM-SCHEDULER.md)
  
- [GroupNodes](https://github.com/WebReflection/group-nodes) - an idea from WebReflection. There was also an early [GitHub discussion](https://github.com/whatwg/dom/issues/736) on "a `DocumentFragment` whose nodes do not get removed once inserted" but that has now been somewhat superseded.
- [DOM Parts API](https://github.com/WICG/webcomponents/blob/gh-pages/proposals/DOM-Parts.md) This was [prototyped and then removed](https://issues.chromium.org/issues/40271855#comment70) from Chrome. 
- [Addressable comments (a very small DOM Parts subset)](https://github.com/WICG/webcomponents/issues/1116)

## [Triptych proposals](https://github.com/alexpetros/triptych) 
- [Support PUT, PATCH, and DELETE in HTML Forms](https://triptychproject.org/proposals/form-http-methods) | [GitHub issue](https://github.com/whatwg/html/issues/3577#issuecomment-2299600987)
- [Button actions](https://triptychproject.org/proposals/button-actions)
