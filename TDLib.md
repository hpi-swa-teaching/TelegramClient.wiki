## Overview
The Telegram-Client is built on the Telegram Database Library ([TDLib](https://core.telegram.org/tdlib)) which provides access to the Telegram API via a JSON interface. The library binaries are downloaded automatically when starting TelegramClient for the first time in an image. 

## Migrating to a new version
We set up a [repository](https://github.com/hpi-swa-teaching/tdlib) that uses GitHub actions to build TDLib. To migrate to a new version, do the following:
- Create a pull request on the tdlib repository and update all version numbers in the build scripts, like [here](https://github.com/hpi-swa-teaching/tdlib/pull/4/files), check that the build is green and merge into master.
- Download the artifacts from the pipeline run on master.
- Create a new release with tag `v1.X.Y` and upload the following release artifacts:
    - `libtdjson.so.1.X.Y` (Linux)
    - `libtdjson.1.X.Y.dylib` (MacOS)
    - zip all four libraries from the `bin/` folder `tdlib-1.X.Y.zip` (Windows)
- Update `TCCFFIClient>>tdlibVersion` to the new version tag.
- Create a PR and run automatic and manual tests on all platforms.