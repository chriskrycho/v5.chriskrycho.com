---
title: Syndicating
subtitle: |
    Why this site and my music site both now get cross-posted to Substack, and thoughts on syndication more generally.

date: 2026-12-23T13:49:00-0700
updated: 2026-12-23T14:00:00-0700
updates:
  - at: 2026-12-23T14:00:00-0700
    changes: Set the record straight on Substack’s feed imports.

tags:
    - site meta
    - writing
    - social media

---

I’ve decided to double down on [a <abbr title="Publish on your Own Site, Syndicate Elsewhere">POSSE</abbr> strategy][posse] for the content on both this website and [my music website][music].

[posse]: https://indieweb.org/POSSE
[music]: https://music.chriskrycho.com

The major “syndication” aspect here is in two parts:

1. Making sure everything I publish here is available wherever other folks are reading.
2. Making sure folks on those platforms know that *this* site is home, and will be here and stable long after those other platforms flame out.

In support of (1) I am therefore publishing this to [Substack][substack], starting today, in addition to the [Atom feed][atom], [<abbr title="JavaScript Object Notation">JSON</abbr> feed][json], [email][email], and [email digest][digest].

[atom]: https://v5.chriskrycho.com/feed.xml
[json]: https://v5.chriskrycho.com/feed.json
[email]: https://buttondown.com/sympolymathesy
[digest]: https://buttondown.com/sympolymathesy-digest
[substack]: https://chriskrycho.substack.com/

I am not actually much of a fan of Substack; the platform is falling into exactly the traps thoughtful observers predicted it would from the outset given its venture capital funding and concomitant need to keep growing and “monetizing” its platform. (You’d think the subscription cut would be a good business model, and you’d be right, but it’s probably not big enough to pay out those <abbr title="ventural capital">VC</abbr> investments.) But there is a big audience there, and I’m inclined to [be everywhere][sivers] (<abbr title="hat tip">HT</abbr>: [Nick Ang][nickang]).

[sivers]: https://sive.rs/socials
[nickang]: https://nickang.com/posse/

For (2), I am just using Substack’s [feed import][feed-import] for this, with a custom feed that includes [a link back here][link-home]. That link is a well-behaved, web-native link; it uses `rel="canonical"` to make it clear for search engines and the like that it is syndicated and that the “source of truth” is the page it was syndicated from. Extremely annoyingly, though, Substack strips the `rel="canonical"`. They really, *really* want to own your content. This is a good-enough solution, though, for folks who are really committed to reading mostly in Substack for whatever reason.

[feed-import]: https://support.substack.com/hc/en-us/articles/360037830351-How-do-I-import-my-posts-from-another-platform-such-as-Mailchimp-WordPress-Medium-or-Ghost
[link-home]: https://github.com/chriskrycho/v5.chriskrycho.com/blob/e2bb80cc649fa33a1f3ab6e7ad53244aa446ab0c/site/_includes/components/atom.njk#L48-L51

{% callout %}

**Edit:** Well, it turns out that that simply doesn’t work: it’s actually a one-time import, *not* support for an ongoing syndication workflow. Because of course it isn’t. Because, again, Substack wants to own your content. Thanks, I hate it.

I guess I’ll iterate on this. Probably what I’ll do is do a weekly syndication email for the main website and copy over music posts. I don’t love it.

{% endcallout %}

Outside my [regular social media fasts][fasting], I will also continue to share my posts pretty much everywhere:

[fasting]: https://v5.chriskrycho.com/journal/reluctantly-returning-to-social-media/#:~:text=Multiple%20times%20a,stresses%2C%20and%20temptations.

- [LinkedIn](https://linkedin.com/in/chriskrycho)
- Bluesky:
    - [the “everything” feed](https://bsky.app/profile/chriskrycho.com)
    - [music only](https://bsky.app/profile/music.chriskrycho.com)
- [Mastodon](https://mastodon.social/chriskrycho)
- [X](https://x.com/chriskrycho) (née Twitter)
- [Instagram](https://www.instagram.com/chriskrycho.music/) and [Facebook](https://www.facebook.com/people/Chris-Krycho-Music/61558541128832/) for my music.

As with Substack, albeit to significantly greater degrees, I am *not a fan* of several of these services, their owners, or their impact on our culture. Unfortunately, I have increasingly also come to think that for my goals and context, being at least somewhat active on each is a kind of necessary ill. I was happy to leave behind social media entirely for some time, but the reasons of professional reach that drew me back in the first place continue to hold.

The line I draw is: my [own turf][turf] is always, *always* the home for everything I do. If the best way to reach someone is to post it to LinkedIn or X, so be it; but the *source* is here.

[turf]: https://ayjay.org/Tending.pdf
