---
title: |
    Next: Role?—2026 Edition
subtitle: |
    I made a huge dent at Vanta, and then I got laid off. Time to see what’s next.

date: 2026-12-15T22:30:00-0700

tags:
    - career
    - software development

featured: true

---

I was laid off from Vanta today, along with 16% of the rest of the company.  (Classic story, [standard contemporary reasons][christina].) I’m looking, effective immediately, for engineering leadership roles, and I’m particularly interested in places that are being thoughtful and rigorous about how they use AI—not just riding the hype train!

[christina]: https://www.vanta.com/changes-to-vantas-team
[next-2023]: https://v5.chriskrycho.com/journal/next/role/

The things I care about haven’t changed [since I last wrote a post like this][next-2023], when I left LinkedIn in autumn 2023. The “<abbr title="artificial intelligence">AI</abbr>” revolution has changed a lot, but it also *hasn’t* changed some things—the most important things. You can expect to hear more on that, and more on how those two themes fit together, in the weeks ahead.

---

I’m incredibly proud of the work I did at Vanta over the past 20 months. It’s no exaggeration to say that Vanta’s engineering system would have been dead in the water multiple separate times without my work in that timespan:

- When I got to Vanta, it had the worst TypeScript type checking performance problems I’ve ever seen. Changing files would make the language server lock up for 45 seconds or more—sometimes it would just crash—before becoming responsive again. Today it’s as snappy as it is in any other codebase.

- Likewise, when I arrived, Vanta’s codebase was multiple big balls of mud. I led the teams that turned those into a well-modularized set of packages that engineers (and <abbr title="large language model">LLM</abbr>s) can work on quickly and effectively, even as the codebase doubled in size this year. (7<abbr title="million lines of code">MLOC</abbr> → 14<abbr title="million lines of code">MLOC</abbr> of TypeScript alone!)

- A year ago, Vanta’s <abbr title="continuous integration">CI</abbr> system was falling over, barely able to keep up with a hundred <abbr title="pull request">PR</abbr>s a day. Last week, we shipped almost 6,000 <abbr>PR</abbr>s in a week. Our tests are faster and more stable; we moved our build system from Turborepo to Bazel; we dramatically reduced our linting times—you name it, I led it.

I’m going to take off the holidays before going into full-on job-hunt mode, but I’d be very happy to [hear from you][email] sooner if you have a role for which I’d be a good fit!

[email]: mailto:hello@chriskrycho.com