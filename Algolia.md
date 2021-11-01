Algolia works the same [as on web.dev](https://github.com/GoogleChrome/web.dev/wiki/Algolia), with minor changes.

- The collection used [is called "algolia"](https://github.com/GoogleChrome/developer.chrome.com/blob/main/site/_collections/algolia.js)
- The generated file is called "dist/algolia.json"
- We index the _rendered output_ of 11ty, not the raw source of each page: this ensures that no `{{ }}` tags make their way into the output, and we strip all HTML tags instead
