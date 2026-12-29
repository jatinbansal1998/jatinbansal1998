<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/room-dark.svg">
  <img src="assets/room-light.svg" width="100%" alt="Jatin Bansal. Something small annoys me. Then I lose a weekend fixing it. A drawing of a desk with a laptop, a phone, a stack of paper and a blinking router. It is night in the room when GitHub is in dark mode.">
</picture>
</p>

By day I'm an Engineering Lead at [Pluang](https://pluang.com), writing Java for the systems behind its crypto exchange and trading platform. The rest of this page is what happens after hours.

### It started with Jenkins

I was tired of opening it in a browser, and Claude couldn't use it at all. The official command line tool is a Java program that takes [about 600 ms to check your login](https://github.com/jatinbansal1998/jenkins-cli#performance).

So I wrote [jenkins-cli](https://github.com/jatinbansal1998/jenkins-cli) in Rust. It takes 15. Sorry, Java.

### Then I kept repeating myself

Mostly to coding agents. So I wrote down how I like to work, as [skills](https://github.com/jatinbansal1998/skills) that Claude Code, Codex and other agents can load.

- [Making things faster](https://github.com/jatinbansal1998/skills/tree/main/optimize-repo): measure first, fix one bottleneck at a time, and show the numbers.
- [Testing](https://github.com/jatinbansal1998/skills/tree/main/writing-tests): run the real thing and don't mock your own code. A test that can't fail proves nothing.
- [Rules that stick](https://github.com/jatinbansal1998/skills/tree/main/enforce-rules): if a written rule keeps getting broken, it needs a check, not better wording.
- [Agent retros](https://github.com/jatinbansal1998/skills/tree/main/agent-retrospective): agents go back through their old sessions and find the mistakes they keep repeating.
- [Sudo without the password](https://github.com/jatinbansal1998/skills/tree/main/sudo-handoff): the agent writes the script, I run one line, and it reads the result itself.

### Small thank-yous

I use a lot of free tools that other people build and look after. When something broke for me, I tried to send a fix back.

- [picosnitch](https://github.com/elesiuta/picosnitch) shows which programs on a Linux machine use the network. It was holding on to deleted files, 18 GB of them on mine. [The fix](https://github.com/elesiuta/picosnitch/pull/50)
- [gogcli](https://github.com/openclaw/gogcli) brings Gmail to the terminal. My bigger searches kept hitting Gmail's rate limit. [The fix](https://github.com/openclaw/gogcli/pull/1257)

Thank you to the maintainers, for the tools and for taking the time to review my patches.

[Resume](https://resume.jatinbansal.com) · [Blog](https://jatinbansal.com) · [LinkedIn](https://www.linkedin.com/in/bansal-jatin) · [X](https://x.com/jatinbansal1998) · [Email](mailto:contact@jatinbansal.com)
