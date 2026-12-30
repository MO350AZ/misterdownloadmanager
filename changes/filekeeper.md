### Added

- **FileKeeper (`filekeeper.net`) direct link resolver** ([#TBD](https://github.com/anefzaoui/misterdownloadmanager/issues/TBD)):
  resolves public `filekeeper.net` links by reading the `/download?f=...` countdown element,
  waiting the bounded server-side countdown, posting `op=download2`, and following the redirect to
  the file server without replaying FileKeeper cookies onto `fetchio.cc`. Pages requiring a captcha
  or password are refused as needing the browser.
