# 0.1: Introduction

The Bitterroot Classification System (BCS) is a library classification system whose main function is to categorize research material in a very specific way, using relatively few characters. It originates from the work of a [linguist](https://github.com/johnrichardsson) and a [programmer](https://github.com/Mase3206) (as most good things do). It's named after the [bitterroot](https://en.wikipedia.org/wiki/Bitterroot), mostly in reference to where it was invented (Montana).

Bitterroot is very good at defining hyper-specific research in a relatively low amount of characters. Consider this example:

> **LN/TU 838.2.V7 H318**

This identifier is specifically for the paper "Vowel Harmony and Disharmony in Tuvan and Tofa" by K. David Harrison, a linguistics conference paper from 1999. There are a few components of this number, and we'll go through each part in detail, as well as detailing what features this identifier features in comparison to the Dewey and Library of Congress approaches.

## 0.1.1 Domains

The first two letters of the call number is the [domain](https://github.com/Mase3206/bitterroot/wiki/Domain) which signifies the general research area of the work - in this case we have **LN**, which is for works of Linguistics or Language. Domains can also have [subdomains](https://github.com/Mase3206/bitterroot/wiki/Subdomain), particularly when the nature of the domain varies greatly depending on geographic area or changes in a gradient fashion. Subdomains are commonly featured in fields like Anthropology (**AT**), Literature (**LT**), Language/Linguistics (**LN**), and Music (**MU**). In our example, **/TU** denotes "Turkic", thus works prefixed with **LN/TU** will highlight **Turkic Languages**.

Although 5 characters may not seem optimal for describing this, let's look at alternate approaches to describing this relatively broad category.

> DDC: **494.3**...

In Dewey, this is also done in, at minimum, 5 characters. However, it's of note that not all language groups are represented equally or fairly under Dewey. Although all Dewey numbers beginning in **4** are language, certain blocks of 400 are reserved entirely for a single language, typically a language of Europe. Thus, French requires only 2 digits of specificity (**44**...), but Chinese, a language with 10 times as many speakers as French, requires 5 (**495.1**...). Not to mention that Dewey separates both languages from their larger language families (languages related to Chinese exist at 494.4... and 494.8..., separated by other languages such as Japanese 494.5...)

It's also worth mentioning that languages with small speaker counts tend to require a much larger amount of specificity in order to be reached within Dewey, and large families outside of Europe will also tend to require more than 5 characters worth of specificity in order to be described. Some of these include Siouan languages (497.52...) Kwa Languages (496.337...) Kartvelian Languages (499.968...).

