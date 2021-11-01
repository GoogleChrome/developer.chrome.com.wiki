(Googlers: this was originally designed at go/dcc-external-data).

developer.chrome.com relies on a wide variety of external data.
It _can_ be built locally via `npm run build-external`, which eventually ends up simply running all JS binaries inside "external/build/", with data expected to be written at "external/data/".
This path is not checked-in to Git.

However, most developers will implicitly sync external data as part of `npm run dev`—which interally will run `npm run sync-external`.
This will pull down the _last known good_ version of this data from the `gs://external-dcc-data` Cloud Storage bucket, which is publicly readable.

## Populating External Data

The `chrome-apps-doc` Google Cloud project has [a Cloud Build action](https://github.com/GoogleChrome/developer.chrome.com/blob/main/.cloudbuild/external.yaml) which runs every hour to build external data.
This does:

- `npm run build-external` to generate external data
- runs a site build to confirm the site builds successfully
- writes the data to the Cloud Storage bucket.

This process can fail—that's by design—and this will alert the team via the Stackdriver notice.
However, the _last known good_ version will not change, so authors will be unaffected.

Failure might occur because e.g., the format or expectations around the external data has changed.
Developers on the site can run `npm run build-external` locally to debug the issue.

## Implementation notes

There are more notes [in the README of the external/ folder](https://github.com/GoogleChrome/developer.chrome.com/tree/main/external).
This includes how to test changes and additions to the external build process.

## Updates to data

**⚠️ If you're making major changes to the data format, consider giving it a version number and changing its filename.**

This is as any change you make might not be immediately built or synced to other clients, especially external data is only considered "out of date" after a few hours ([defined in "maybe-sync-external.js"](https://github.com/GoogleChrome/developer.chrome.com/blob/main/external/maybe-sync-external.js)).
