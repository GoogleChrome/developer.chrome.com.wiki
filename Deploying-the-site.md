developer.chrome.com is hosted on App Engine under the `chrome-apps-doc` project.
(You can access the deployed site [directly](https://chrome-apps-doc.appspot.com/) if you want.)

The choice of App Engine is largely dictated by internal Google requirements: the subdirectories [/devsummit/](https://developer.chrome.com/devsummit/) and [/origintrials/](https://developer.chrome.com/origintrials/) are routed to different App Engine projects, configured in a way that is unique to Google internal Cloud projcts.

Even though developer.chrome.com uses App Engine and not Firebase Hosting, much of the way we build using Cloud Build is the same [as on web.dev](https://github.com/GoogleChrome/web.dev/wiki/Deploying-the-site).

This includes the automated fashion in which builds are undertaken.
You can deploy builds manually, but unless you disable the tasks set up in Cloud Scheduler (which eventually trigger Cloud Builds), then your work will get overwritten every hour or so.

Algolia works roughly the same way, generating "dist/algolia.json" which is read and indexed as part of the build.