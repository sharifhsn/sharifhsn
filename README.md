# Sharif Haason @sharifhsn

I'm a Product Engineer at Monark Markets.

[sharifhsn.dev](https://sharifhsn.dev/) · [Writing](https://sharifhsn.dev/blog/) · [Resume](https://sharifhsn.dev/resume/)

## What I've been working on lately

I've been following Rust since 2021. I now keep [a list](https://riir.sharifhsn.dev/) of which programs have been rewritten in Rust, which ones people have attempted to rewrite, and which ones nobody seems to have gotten around to yet. If you know of one I've missed, [feel free to add it](https://github.com/sharifhsn/rust-rewrite-index#add-or-fix-an-entry).

I've also been working on [Imre](https://imre.sharifhsn.dev/), an ahead-of-time compiler for typed Python. One problem I ran into in [my fork](https://github.com/sharifhsn/imre/commit/8ff7da2c9e0109ed2dff5adb8b72ace5ee58fb4f) is how to compile something as innocuous as `a[i] != b[i]` in a loop. The third character in `"abc"` starts at byte 2. The third character in `"aéb"` starts at byte 3. I'd rather not count from the beginning of both strings every time I go through the loop, so I keep track of where I am in each string separately.

## Other projects

* [Rowla](https://sharifhsn.dev/experiments/rowla/) — I wanted a Windows-style taskbar on my Mac. If I have five terminal windows open, I want five buttons.
* [Wedeo](https://github.com/sharifhsn/wedeo) — An incomplete Rust rewrite of FFmpeg. You can [decode a video in your browser](https://wedeo.sharifhsn.dev/) using the same H.264 and VP9 decoders as the command line tool.
* [Cargo](https://cargo.sharifhsn.dev/) — How much of your `target` directory can you delete, and how much of it do you end up recompiling? I've been experimenting with this in [my fork of Cargo](https://github.com/sharifhsn/cargo).
* [cilly](https://github.com/sharifhsn/cilly) — I've been working on a standalone version of [FractalFir's](https://github.com/FractalFir/rustc_codegen_clr) library for generating .NET assemblies in Rust.

## About Me

I'm a software engineer with a passion for **Rust**, infrastructure, and politics.

I studied financial engineering at Stevens and [implemented models from four of my classes in Rust](https://github.com/sharifhsn/fe2). I've also worked on [LD score regression](https://sharifhsn.dev/experiments/ldsc/) and contributed [a few performance optimizations to hexyl](https://github.com/sharkdp/hexyl/pull/173).

I am always following current events and markets, and I love to dive deep into the macro view of an issue.

---

<details>
<summary>Education, experience and skills</summary>

## Education

**Stevens Institute of Technology** — Master's in Financial Engineering (December 2025)
* Studied the pricing of derivatives in equity, fixed income, and credit markets using analytical and computational methods like finite difference, Monte Carlo simulation, and trees.
* Research capstone: [Implied Willow Tree for Treasury Futures](https://fsc.stevens.edu/implied-willow-tree-for-treasury-futures/).

**Rutgers University** — Bachelor's in Computer Science (January 2024)
* Educated on a wide variety of topics, ranging from low-level OS development, to data science and artificial intelligence, and to programming language theory. This is where my passion for coding comes from.

---

## Experience

**Monark Markets** — Product Engineer (April 2026 – present)

**OurFirm.ai** — Data Engineer (February 2026 – April 2026)

**El Mashta LLC** — AI Engineer (June 2025 – September 2025)

**Hanlon Financial Systems Lab, Stevens Institute of Technology** — Lab Assistant
* Assisted students and faculty with using lab workstations and Bloomberg Terminals.
* Engaged in long-term projects, such as a software refresh of all workstations and a virtual machine manager for H100 GPUs.

**Cloudnosys** — DevSecOps Engineer (June 2023 – September 2024)
* Wrote security controls in JavaScript used to audit AWS accounts for compliance with security protocols.

**Rutgers University** — Intern
* Designed a Power App for course schedule changes, as well as other assorted development tasks.

---

## Skills

**Most Proficient:** Python, Rust  
**Experience with:** C, C++, Java, JavaScript, R

</details>

<!---
sharifhsn/sharifhsn is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
