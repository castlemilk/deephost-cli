# Install the DeepHost CLI

Install the `deephost` command to develop handlers locally, publish images and run private jobs. The public release supports macOS and Linux on Intel/AMD 64-bit and ARM64. On Windows, run it inside WSL.

## Install on macOS or Linux

Run this from any directory with Bash, curl and a SHA-256 utility (`shasum` or `sha256sum`).

**Install the latest release**

```bash
curl -fsSL https://github.com/castlemilk/deephost-cli/releases/latest/download/install.sh | bash
```

The installer selects the binary for your machine, checks its SHA-256 digest and places the command in `~/.local/bin`. Installation works without a GitHub account or administrator privileges. Hosted commands open DeepHost sign-in when needed.

## Check your installation

If your shell cannot find `deephost`, add its directory to your current shell. Put the same line in your shell profile to keep it for future sessions.

**Set the default install path**

```bash
export PATH="$HOME/.local/bin:$PATH"
```

**Verify and explore**

```bash
deephost version
deephost --help
deephost docs
```

`deephost docs registry` prints the registry guide as Markdown, even offline. Each binary includes the guides available when it was built. Use the [online index](/llms.txt) for pages added since your release.

To try a local project, start a handler (`deephost docs development`). For a hosted workflow, deploy an image (`deephost docs cli`) or run a private job (`deephost docs jobs`). To work from chat, connect your assistant (`deephost docs mcp`) and choose a DeepHost skill (`deephost docs skills`).

## Update or pin a version

Run the install command again to update. To select a specific release or another writable directory, pass options after `bash -s --`.

**Install a pinned version**

```bash
curl -fsSL https://github.com/castlemilk/deephost-cli/releases/latest/download/install.sh | bash -s -- --version 0.6.1 --bin-dir "$HOME/bin"
```

If another program already owns the destination named `deephost`, select a separate directory. This is useful if you also run the DeepHost operator CLI. The installer prints the PATH entry for whichever directory you choose. The [public releases](https://github.com/castlemilk/deephost-cli/releases) include binaries, the installer and SHA256SUMS.

## Find the source for a release

Run `deephost version` and find the matching `cli-vVERSION` tag on the [public releases page](https://github.com/castlemilk/deephost-cli/releases). Starting with the release after 0.6.1, each release includes a `release.json` file with the exact source commit and links to both GitHub Releases. Opening the source link requires access to the private repository.

The default installer follows the latest stable version. To try a release candidate, use its full version, including the `-rc.N` suffix, with `--version`.
