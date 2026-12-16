---
title: Deactivated vs. Deleted
subtitle: One of these is good for users, the other good for companies.

date: 2026-12-16T13:50:00-0700
tags:
    - software development
    - design

---

Apropos of pulling back up yet another Google Doc[^1] which had the author shown as “Deleted Account”—

![Sure would be nice if I knew who wrote this, wouldn’t it?](https://cdn.chriskrycho.com/images/deleted-account.png "screenshot of Google Docs comment which shows the author as ‘Deleted Account’ and reads ‘This comment used to be attached to a person, and now it isn't, which loses something pretty dang important about it!’")

If you’re a service like Google Docs, you should not charge people for the privilege of showing users who are deactivated. A “deleted” user should be an extremely rare need from a *user* perspective. It’s usually forced on users by the provider charging for all users in their system and making no distinction between active and inactive users. This makes users choose between a terrible user experience, as shown in the screenshot above, and paying a lot more money for what frankly ought to be the baseline.

Look: when you’re at Google’s scale, this kind of optimization probably “makes sense” from a certain, cost-oriented perspective. But that is the wrong starting point for design questions. The right starting point is: What is good for users? It’s fine—good, in fact!—to let your engineering and business constraints inform which features you ship in the first place. The intersection of those constraints is what makes for a good product, though. If your engineering or business constraints mean you cannot ship a feature in a way that is good for users… don’t ship it!

The trick, of course, is that in most big companies (or companies that aspire to be big companies), saying “no” that way is much harder than saying “yes” is.

See also:

- Marcin Wichary’s post [A thousand yeses for every yes][yes], on the theme of another of Google’s products (though Google is far from alone in this!) just never saying “no” to something that could go into the product.

- Jim Nielsen’s post [Absorbing Friction][friction], including this lovely bit:

    > A big part of making good software is basically just asking yourself this question over and over:
    >
    > *How can I make my life a little harder, so other people’s lives can be easier?*

    That’s the job!

[yes]: https://unsung.aresluna.org/a-thousand-yeses-for-every-yes/
[friction]: https://blog.jim-nielsen.com/2026/absorbing-friction/

[^1]: This was last week, before I got [laid off][layoff]. I should have published it over the weekend! _C’est la vie_, I suppose! It strikes me with some bemusement that not that long from now, that Deleted Account will be *me*.

[layoff]: https://v5.chriskrycho.com/journal/next-role-2026-edition/

