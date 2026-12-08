# revision (2016, archived)

This was an early experiment, from 2016, in editing code in the browser on top of git's data model:

- trees and blobs in a git-compatible graph;
- a content-addressed sync protocol over WebSockets (see [`doc/cas-protocol.md`](doc/cas-protocol.md));
- importing from GitHub;
- running what you edit through a service worker.

It's no longer maintained, and this repository is archived.

The ideas live on in **[revision.studio](https://revision.studio/)**. There, each save from your coding agent is live at a URL within a second, and each git push is a deploy.
