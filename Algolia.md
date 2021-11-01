Algolia works the same [as on web.dev](https://github.com/GoogleChrome/web.dev/wiki/Algolia), with minor changes.

- The collection used is called "algolia"
- The generated file is called "algolia.json"
- We index the rendered output of 11ty, not the raw source of the template—this ensures that no {{ }} tags make their way into the output, and we strip all HTML tags instead
