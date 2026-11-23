# Tidecoin detached release signatures

This repository stores public code-signing signatures and notarization tickets
used to assemble signed Tidecoin release packages from Guix build outputs.
It must not contain private signing keys or Apple API credentials.

Builder checksum attestations are maintained separately in
[tidecoin/guix.sigs](https://github.com/tidecoin/guix.sigs).

## 1.0.0rc4

- Source tag: `v1.0.0rc4`
- Source commit: `78aca4a6b656f43a1efe4b43cf884214219b6c09`
- Included platform: macOS Apple Silicon (`arm64-apple-darwin`)
- Signature paths: `osx/arm64-apple-darwin/`

The signatures were applied successfully to copies of the matching Guix-built
rc4 application and all ten standalone executables with the Guix-provided
signapple on Linux. The app's notarization ticket is included. Verification of
the final assembled package on macOS remains pending and must be completed
before distribution. Windows packages remain unsigned; this release contains
no Windows code-signing payloads.

Use Tidecoin's `contrib/guix/guix-codesign` with this repository supplied through
`DETACHED_SIGS_REPO` and `HOSTS=arm64-apple-darwin`. The script uses the committed
repository contents, so the release signatures must be committed and tagged
before producing the final packages and checksum attestations.
