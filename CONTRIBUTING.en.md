# Contributing

[Türkçe](CONTRIBUTING.md)

You don't have to write code. Reporting a bug, fixing a translation or trying an app on a different device all help.

## What would you like to do?

| You want to | Do this |
|---|---|
| Report a bug | In the app's repository: **Issues → New issue → Report a bug** |
| Suggest a feature | Same place, **Suggest a feature** |
| Fix a translation | Same place, **Fix a translation**, or open a pull request directly |
| Propose a new app | **App idea** in the [merkez](https://github.com/nosub-apps/merkez/issues/new/choose) repository (*merkez* means "hub") |
| Report a security issue | Don't open an issue; follow [SECURITY.md](SECURITY.md) |
| Write code | Read on |

Turkish and English are both welcome.

## Rules that don't bend

A contribution can't be accepted if it adds any of these, however well written it is:

- Telemetry, analytics, ads or automatic crash reporting
- Mandatory accounts, paid features or locked features
- Network access the app doesn't need to do its job
- Code, logos, icons or interface designs taken from another product
- A dependency whose license is incompatible with GPLv3

The full list is in [STANDARTLAR.md](https://github.com/nosub-apps/merkez/blob/main/STANDARTLAR.md) (Turkish).

## Contributing code

1. **Start with an issue.** Apart from small fixes such as typos, open an issue or comment on an existing one before you write code. We'd hate for you to spend time on something that can't be merged.
2. **Fork and create a branch** named `type/short-description`, for example `fix/blank-page` or `feat/rotate-pages`.
3. **One topic per pull request.** If you notice something else along the way, open a separate issue.
4. **Add tests.** If you change the core logic, its tests change too. For a bug fix, write the test that catches the bug first.
5. **Update both languages.** Every new piece of interface text needs a Turkish and an English version. If you don't speak Turkish, say so in the pull request and we'll write it.
6. **Open a pull request** and fill in the template. Automated checks have to pass before it can be merged.

### Pull request titles

Use `type: short description`. The title becomes the commit message when the pull request is merged.

| Type | When to use it |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `i18n` | Translation |
| `refactor` | Code change with no change in behavior |
| `test` | Tests only |
| `ci` | Automation and builds |

Example: `fix: crash when opening an encrypted pdf`

There are no rules for the commits inside your branch. Short and clear is enough.

## Translation

Don't translate word for word. Ask yourself what the text would say if the app had been written in that language from the start. Error messages should tell people two things: what happened, and what to do next.

## License

Your contribution is published under the license of the repository you contribute to (GPLv3). Only submit work you wrote yourself or have the right to share under that license.

## Response times

This is a volunteer project, so replies can take a while. If a week goes by in silence, a short comment on the thread is fine.
