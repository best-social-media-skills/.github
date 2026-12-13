# Contributing

Open an issue to report a bug, ask for a platform or a format, or propose a change. Issues are public: leave out keys, passwords and private links.

Never report a vulnerability in an issue. Follow the [security policy](https://github.com/best-social-media-skills/.github/blob/main/SECURITY.md).

## Report a bug

1. Update the skill to its latest release and try again. The skill's README has the update command for each way of installing.
2. Look for your message or error code in the Troubleshooting section of the README, then in the open issues.
3. Open a bug report in the skill's repository. The [organization page](https://github.com/best-social-media-skills) lists them all.

A good report holds:

- the skill and its version, which is in the first lines of its `SKILL.md`;
- the agent you use and its version, your operating system, and what `node --version` prints;
- what you asked the agent, or the command you ran;
- the post file (the JSON the skill checks), cut down to the smallest one that still shows the problem;
- the exact message: the full output, copied as text.

Before you paste a post file, replace account ids, links to media that is not public, and any text you have not announced yet.

## Ask for a platform or a format

- For a format missing from a skill, open a platform or format request in that skill's repository.
- For a platform that has no skill yet, open the request in the [`.github` repository](https://github.com/best-social-media-skills/.github).

Say what you want to publish and link the platform's public documentation for it. A skill can publish only what the service named in its README can publish, so some requests have to wait for that service.

## Propose a change

Start with an issue that says what is wrong or missing and what you would change. An issue is the way in because each release replaces the files of a skill's repository: a change committed directly to a public repository is overwritten by the next release.

You can open a pull request to show the change. It is read as a proposal. If it is accepted, a maintainer carries it over into a release, and the pull request itself is closed without being merged.

For a change to a platform limit, link the public page that states it.

The skills are under the MIT license. By proposing a change, you agree that it is released under the same license.
