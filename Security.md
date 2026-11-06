Found a way to break DevStream, or to bend its rankings? Please tell us privately first. A public issue hands the trick to everyone before we can close it.

The full policy is [SECURITY.md](https://github.com/devstreamhq/devstream/blob/main/SECURITY.md). Here's the short version.

## How to report

1. Open the [Security tab](https://github.com/devstreamhq/devstream/security) of the repo.
2. Select **Report a vulnerability**.
3. Tell us what you found, how to reproduce it, and what an attacker could do with it.

Only you and the maintainers can see the report. There's no email address to hunt for.

## What to expect

| When | What |
| --- | --- |
| Within 48 hours | We acknowledge your report. |
| Within 7 days | Our first assessment: whether we can reproduce it, how serious it is, and what we plan to do. |
| Within 90 days | Coordinated disclosure, agreed with you. |

We'll credit you in the advisory if you'd like. We fix security problems on `main` and in the latest release.

## What's in scope

- **The bot and its workflows.** Anything that lets someone run code, read secrets, write to the repo, or push the bot into a decision it shouldn't make.
- **The site.** Script injection, broken escaping of entry data, anything that turns the leaderboard against the people reading it.
- **Data integrity.** Getting an entry listed past the [Quality Bar](Quality-Bar), keeping one alive that should be removed, or removing someone else's.
- **Likes gaming.** A way to inflate Likes that slips past the [trust rule and burst checks](Likes-and-Ranking#how-we-stop-like-gaming) counts, even when no code misbehaves.

## What isn't

- **Holes in a listed repo.** Report those to that project through its own security policy. If a listed repo is malicious, [report the entry](Reporting-an-Entry) and pick "Malicious".
- Flooding the issue tracker, and anything that needs a compromised maintainer account.

## Safe harbour

Research in good faith is welcome. Test against your own accounts and test repos, stop once you've shown the problem, and give us the time above before going public. Do that, and we won't pursue legal action. Not sure whether something's covered? Ask in the advisory first.
