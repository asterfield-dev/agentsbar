<p align="center"><img src="docs/img/hero.svg" width="100%" alt="agentsbar"></p>

<h2 align="center">See what is left before it runs out.</h2>

<p align="center">The limits of Claude, Codex, Cursor and twelve others in the menu bar or the tray,<br/>and every token you ever used with them. No account, about 40 MB of memory.</p>

<p align="center"><a href="https://github.com/asterfield-dev/agentsbar/releases"><img src="docs/img/macos.svg" width="33.3%" alt="macOS 11 or later"></a><a href="https://github.com/asterfield-dev/agentsbar/releases"><img src="docs/img/windows.svg" width="33.3%" alt="Windows 10 or later"></a><a href="https://github.com/asterfield-dev/agentsbar/releases"><img src="docs/img/linux.svg" width="33.3%" alt="Linux with glibc 2.35 or later"></a></p>

<p align="center"><b>The first release is still being made.</b> It will be in the <a href="https://github.com/asterfield-dev/agentsbar/releases">releases</a>.</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/panel-dark.png">
  <img src="docs/img/panel-light.png" width="100%" alt="The panel under the icon: 72 million tokens today, Claude with 62% left and Codex with 71%. Beside it the card of Claude with each of its limits">
</picture>

## Can I still start this today?

<table>
  <tr>
    <td width="33%" valign="top"><img src="docs/img/forecast.svg" width="100%" alt="A week that would run out on Friday lasts after all"><br/><br/><b>It says when a limit runs out.</b><br/>From how fast you work, days before it happens.</td>
    <td width="33%" valign="top"><img src="docs/img/worth.svg" width="100%" alt="The plan stays at 200 dollars, the same work at API prices goes up to 2,914"><br/><br/><b>It says what a plan was worth.</b><br/>What you paid, beside what the same work costs at API prices.</td>
    <td width="33%" valign="top"><img src="docs/img/tools.svg" width="100%" alt="The marks of fifteen tools, one lit after the other"><br/><br/><b>The icon is the tool in use.</b><br/>Go from Claude to Codex, and it shows what is left there.</td>
  </tr>
</table>

- It takes the sign-ins your tools already have on this computer. It reads them and changes none.
- Your history is there from the first minute: it comes out of the logs of the tools.
- Several accounts of one tool stand side by side.
- 16 languages, light and dark, and one small file repaints every window.

## Your year is a city

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/year-dark.webp">
  <img src="docs/img/year-light.webp" width="100%" alt="A window with a city that sways: each house is a day, and the tokens of the day are its height">
</picture>

Each house is a day, and its tokens are its height. Turn it, or throw a stone into it.

## Where it all went

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/statistics-dark.png">
  <img src="docs/img/statistics-light.png" width="100%" alt="The statistics of 30 days: 5.1 billion tokens, a bar for each day, and a list of the tools with their share">
</picture>

By hour, day or month, by tool, company, model or project. Take it along as a picture or as CSV.

## Without the window

```sh
agentsbar quota --fail-under 20      # exit 10 when less than 20% of a limit is left
agentsbar usage --group model --days 7
agentsbar value                      # what the plans cost, and what they gave back
```

Each answers in JSON, so an agent can look first and then start something long.

## What leaves your computer

- **The question how much is left.** It goes straight to the service it is about, with the sign-in you have there. We never see it.
- **Questions to us:** for new prices, a new version, and whether a service says it has trouble. There is nothing about you in them.
- **What broke.** Which part of agentsbar, when, and on which version and system. It is there to mend it before you have to write to us.
- **How much your plan held,** once a week, for each model. Out of many of these everybody learns what a plan really gives. The server keeps it without a time and without who it came from.

No names, no folders, no projects, no texts, no accounts, no keys. One switch in **Settings → General** turns the last two off, and shows what was sent.

- **If you sign in with an Asterfield account,** how many tokens you used on each day. One number for a day, to add up your computers on one page that only you see. Without an account nothing of this is sent, and everything else works the same.

Your history, your accounts and your projects stay in a file on your computer.

---

<p align="center">
  <img src="https://img.shields.io/badge/languages-16-2B85EE?style=for-the-badge&labelColor=0A4FB4" alt="16 languages">
  <img src="https://img.shields.io/badge/written%20in-rust-2B85EE?style=for-the-badge&labelColor=0A4FB4&logo=rust&logoColor=white" alt="written in Rust">
</p>

<p align="center">
  <a href="https://slint.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img alt="#MadeWithSlint" src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" height="48"></picture></a>
</p>

<p align="center">© 2026 Asterfield. Free to use, see <a href="LICENSE">LICENSE</a>. The other half of the desk is <a href="https://github.com/asterfield-dev/hitpad">hitpad</a>.</p>
