---
title: FuelIn + FoodNoms
subtitle: |
    An _ad hoc_ way to “bring your own food log” to FuelIn, because I *profoundly* prefer Foodnoms for input.

date: 2026-12-01T18:44:00-0700

tags:
    - fitness
    - software

qualifiers:
    audience: |
        People interested in nutrition and food tracking, and particularly who are using FuelIn (or similar) but would prefer a different food logger.

---

For the past six months or so, I have been using [FuelIn](https://fuelin.com) for guidance on nutrition around endurance sports training, and therefore also for logging my food. Before that, I was using [Foodnoms](https://foodnoms.com) for food logging. As of this week, I’m back to using Foodnoms, because I was so tired of using FuelIn’s very *so-so* food logging features.[^so-so]

The hope was that I could simply log there and have FuelIn read it, because FuelIn *does* use Apple Health. Unfortunately, FuelIn *only* uses Apple Health as a strange intermediate <abbr>API</abbr> for connecting to [MyFitnessPal](https://www.myfitnesspal.com) and [Lose It!](https://www.loseit.com). Insofar as FuelIn has bespoke integrations, those two make sense: they are by far the biggest players in the space. However, I rather dislike both for a variety of reasons,[^dislike] which is what led me to Foodnoms in the first place. Whatever FuelIn is doing with Apple Health is not a general-purpose approach that other apps can plug into, though. It simply won’t read data from Apple Health unless logged specifically by MyFitnessPal or Lose It!.

(FuelIn also doesn’t *write* to Apple Health, which means no other app can read the info from the food you log with FuelIn, which I also find quite annoying. I don’t think this is a case of malicious lock-in or any such, but “being a good citizen of the Apple ecosystem” is clearly not a high priority for the FuelIn folks. Which is fair enough, but I certainly wish it *were*.)

My workaround takes advantage of the fact that FuelIn accepts input in terms of raw grams of carb, fat, and protein. I log the food in Foodnoms, then note those macronutrient values, and enter just those into FuelIn. (Here, the fact that FuelIn doesn’t log to Apple Health is an upside: no worries about double counting these macros.) That means logging is fast and easy and just the way I like it in Foodnoms, and I can still get the useful “coaching” mechanics from FuelIn, especially around timing for fueling for training. The overhead of copying over the macro grams is pretty minimal, so this is working well so far.

Hopefully this workaround helps someone else interested in a “bring your own food log”[^BYOFL] approach to FuelIn.

[^so-so]: Too short a memory of recently eaten foods, poor organization of favorites and meals, a default of using <abbr>AI</abbr>-generated suggestions instead of a general library when inputting a generic item, lack of support for tracking other macronutrients…

[^dislike]: For one, they are services that have my data off on the web somewhere, rather than stored totally locally if I so desire. For another, their user interfaces are pretty bad. Most of all, both are oriented almost entirely around *losing weight*… which is not my goal!

[^BYOFL]: A term borrowed from [MacroFactor’s support][mf-byofl] for this exact feature, though it has its own limitations as well.

[mf-byofl]: https://macrofactor.com/version-2-9-3/#:~:text=MacroFactor%20can%20now,of%20MacroFactor’s%20coaching.