# Tidecoin detached release signatures

This repository stores public code-signing signatures and notarization tickets
used to assemble signed Tidecoin release packages from Guix build outputs.
It must not contain private signing keys or Apple API credentials.

Builder checksum attestations are maintained separately in
[tidecoin/guix.sigs](https://github.com/tidecoin/guix.sigs).

## 1.0.1

- Source tag: `v1.0.1`
- Source commit: `636ff92ade79a2e737faa9753273edf1a8dc695f`
- Included platform: macOS Apple Silicon (`arm64-apple-darwin`)
- Signature paths: `osx/arm64-apple-darwin/`

On Linux, Guix’s signapple applied and verified the signatures on copies of the
1.0.1 application and all ten standalone executables. Test the final assembled
packages on macOS before distribution. Windows packages remain unsigned.

Use Tidecoin's `contrib/guix/guix-codesign` with this repository supplied through
`DETACHED_SIGS_REPO` and `HOSTS=arm64-apple-darwin`. The script uses the committed
repository contents, so the release signatures must be committed and tagged
before producing the final packages and checksum attestations.
