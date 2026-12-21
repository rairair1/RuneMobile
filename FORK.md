# About this fork

rairair1/RuneMobile is a private copy of [audaro/RuneMobile](https://github.com/audaro/RuneMobile) (BSD 2-Clause,
like RuneLite), imported at release 0.10.3 with full history. The goal is to audit it, run it from our own builds,
and do the upstream RuneLite merges ourselves instead of relying on the original maintainer.

**This is an unapproved third-party client.** Logging in with it can get an account banned. Use a throwaway account
only, never your main.

- [Security audit](docs/fork/audit.md): what the code does with your login, where it connects, and what still
  depends on third parties.
- Remotes: `upstream-runemobile` (audaro/RuneMobile) and `upstream-runelite` (runelite/runelite). See
  [docs/dev/upstream-release.md](docs/dev/upstream-release.md) for the merge procedure.
- CI and the upstream check are paused in this copy (they target `master` and cost private-repo minutes) until they
  are adapted to `main` and our own keys.
