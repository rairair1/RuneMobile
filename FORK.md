# About this fork

rairair1/RuneMobile is a copy of [audaro/RuneMobile](https://github.com/audaro/RuneMobile) (BSD 2-Clause, like
RuneLite), imported at release 0.10.3 with full history. The goal is to audit it, run it from our own builds, and
do the upstream RuneLite merges ourselves instead of relying on the original maintainer.

**This is an unapproved third-party client.** Logging in with it can get an account banned. Use a throwaway account
only, never your main.

- [Security audit](docs/fork/audit.md): what the code does with your login, where it connects, and what still
  depends on third parties.
- **Builds:** every push to `main` builds the iOS app on GitHub's macOS runners and publishes it as a `main-<N>`
  prerelease on this repository (`.github/workflows/release-hosted.yml`). Android is not built: this fork has no
  Android release key.
- **Game updates:** the app looks for signed game-update sets on this repository's `game-update` release. Until our
  own signing keys replace upstream's in `ios/app/RuneMobile/RMGameUpdate.m`, no set can be published, so each game
  update needs a new build.
- **Staying current:** `upstream-sync.yml` checks every 6 hours. It fails when runelite/runelite is ahead of `main`
  and warns when audaro/RuneMobile is. Remotes `upstream-runelite` and `upstream-runemobile`;
  [docs/dev/upstream-release.md](docs/dev/upstream-release.md) has the merge procedure.
- The iOS Java runtime is copied from audaro's `ios-jre-dep` release into ours, pinned by SHA-256
  (`.github/workflows/bootstrap-ios-jre.yml`).
