# LÖVE 11.5 for iOS (unsigned ipa)

A GitHub Actions workflow that builds [LÖVE](https://love2d.org) 11.5 for iOS on a macOS runner, straight from
love2d's official release zips (`love-11.5-ios-source.zip` and `love-11.5-apple-libraries.zip`, checked
against their SHA-256 sums), with code signing off. The result is published as the `love-11.5` release:
`love-11.5-unsigned.ipa`.

To run a game with it, put the game's `.love` file at the top of `Payload/love.app` inside the ipa. LÖVE runs
a bundled `.love` straight away. Then sign and install it with Sideloadly or another re-signer.

Runs on every push to `main`, or by hand from the Actions tab.

LÖVE is under the zlib license; see `license.txt` in the source zip.
