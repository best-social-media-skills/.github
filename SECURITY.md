# Security policy

Report a vulnerability privately, through GitHub's private vulnerability reporting. Do not open a public issue or pull request for it, and do not describe it in an existing one.

## Supported versions

| Version | Supported |
| --- | --- |
| The latest release of each skill | Yes |
| Any earlier release | No |

Fixes go into a new release. If you use an earlier one, update first and check whether the problem is still there.

## Report a vulnerability

1. Open the repository of the skill concerned. The [organization page](https://github.com/best-social-media-skills) lists them.
2. Open its Security tab, which GitHub may show as "Security and quality".
3. Click "Report a vulnerability", fill in the form and submit it.

You need a GitHub account. GitHub's guide to [privately reporting a vulnerability](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately) shows each step.

Use this for a problem in the skill itself, for example:

- a script that reads, writes or sends something it should not;
- a post file or a media file that makes a script run code;
- instructions that lead the agent to publish without your approval, or to reveal a key.

A vulnerability in a platform, in your agent, or in the service named in the skill's README goes to whoever runs it.

## What to include

- The skill, its version and how you installed it.
- Your agent, operating system and Node.js version.
- The steps that reproduce the problem, with the smallest post file or request that shows it.
- What someone could do with it.

Replace every real key, account id and private link with a made-up one. If a key of yours has been exposed, revoke it first, at the service that issued it.

## What to expect

- The report is visible to you and the maintainers until an advisory is published.
- The maintainers answer in the report itself, and may ask you for more detail there. No response time is guaranteed.
- If the problem is confirmed, it is fixed in a new release of the skill. If it is not, the maintainers tell you why in the report.
- Please keep the details private until the fix is released. GitHub credits you on the advisory, and you can decline the credit.
