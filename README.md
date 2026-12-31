<div align="center">
  <a href="https://atomic.radio"><img src=".github/assets/readme-banner.png" alt="atomicradio. The future of radio is here." width="100%" /></a>
  <br /><br />
  <p>Our fork of the PreMiD Activities.<br />Show what you're listening to on atomicradio in your Discord status.</p>
  <p>
    <a href="https://premid.app/library/atomicradio"><strong>Get the presence</strong></a>&nbsp;&nbsp;·&nbsp;
    <a href="https://atomic.radio">atomic.radio</a>&nbsp;&nbsp;·&nbsp;
    <a href="https://premid.app">PreMiD</a>&nbsp;&nbsp;·&nbsp;
    <a href="https://discord.gg/ZvYGRS57cs">Discord</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/PreMiD-Activity-212325?style=flat-square&logo=discord&logoColor=a9f923&labelColor=131517" alt="PreMiD Activity" />
    <img src="https://img.shields.io/badge/Language-TypeScript-212325?style=flat-square&logo=typescript&logoColor=a9f923&labelColor=131517" alt="Language: TypeScript" />
    <img src="https://img.shields.io/badge/License-MPL%202.0-212325?style=flat-square&logo=mozilla&logoColor=a9f923&labelColor=131517" alt="License: MPL 2.0" />
  </p>
</div>

## What this is

[PreMiD](https://premid.app) shows what you're doing in your browser as your Discord status. This repository is our fork of [PreMiD/Activities](https://github.com/PreMiD/Activities), the collection of all activities in the PreMiD store. We use it to send changes to the atomicradio presence to PreMiD as pull requests.

The presence itself lives in PreMiD's repository, in [`websites/A/atomicradio`](https://github.com/PreMiD/Activities/tree/main/websites/A/atomicradio).

## The atomicradio presence

While you listen on [atomic.radio](https://atomic.radio), your Discord status shows:

- the title, artist and cover of the current track
- the space you're listening to
- how far the track has played
- a **Listen** button that opens the space for your friends

Anywhere else on the site, it shows that you're browsing.

To use it, install [PreMiD](https://premid.app/downloads) and add [atomicradio](https://premid.app/library/atomicradio) from the store.

## Making changes

1. Sync this fork with [PreMiD/Activities](https://github.com/PreMiD/Activities) on GitHub.
2. Create a branch for your change.
3. Edit `websites/A/atomicradio/presence.ts` and raise the `version` in `metadata.json`.
4. Follow the [PreMiD documentation](https://docs.premid.app) and the [commit convention](.github/COMMIT_CONVENTION.md).
5. Open a pull request to PreMiD/Activities.

## Community

Reach the team on the [official Discord server](https://discord.gg/ZvYGRS57cs), or see the [open positions](https://atomic.radio/apply) if you want to contribute.

## License

[Mozilla Public License 2.0](LICENSE), like the PreMiD repository this fork is based on.
