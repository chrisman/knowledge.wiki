# versioning

1. [semver](#semver)
2. [alternatives](#alternatives)
3. [Further Reading](#further-reading)

there are lots of types of versioning practices

## semver

semantic versioning

semver exists to allow / encourage shipping broken code.
by definition a major version introduces breaking changes.
that is,
if you upgrade to a new major version,
you should expect your code to no longer work.
this is insane!
why would you ever do that?

Spec-ulation Keynote - Rich Hickey:
https://www.youtube.com/watch?v=oyLBGkS5ICk&t=1793s

## alternatives

not semver

- [calver](https://calver.org/): YYYY-MM etc, for timed released
- [solover](https://beza1e1.tuxen.de/SoloVer): a single number that goes up
- [zerover](https://0ver.org/): never releasing a major version
- [perver](https://git.tilde.town/dozens/tbls/src/branch/main/doc/versions.rec): releases based on the periodic table
- [tarotver](https://coolguy.website/versionIII/): pick a tarot card
- flipflopver: odd numbered releases are unstable, evens are stable (see: node.js)
- [hashver](https://miniscruff.github.io/hashver/): YYYY.MM.Hash. tied to git commit hashes. unambiguous.
- [pride versioning](https://mastodon.online/@nikitonsky/113691789641950263): Proud.Normal.Shame
- piver: "Since version 3, TeX has used an idiosyncratic version numbering system, where updates have been indicated by adding an extra digit at the end of the decimal, so that the version number asymptotically approaches π. This is a reflection of the fact that TeX is now very stable, and only minor updates are anticipated"
- fiver: releases converge on the number 5
- [sentimental](https://web.archive.org/web/20200414234137/http://sentimentalversioning.org/): just do something creative and original
- [effver](https://jacobtomlinson.dev/effver/): Effort based versioning. Macro.Messo.Micro
- [romver](https://github.com/romversioning/romver): Romantic versioning. HUMAN.MAJOR.MINOR
- romcomver: When your code and its release have a meet cute and decide to see where this thing goes.
- rover: bow wow wow
- octobver: ???

## Further Reading

Why and How I Version My Blog

> When I moved this blog from WordPress to Hugo, I added a version number to the footer.
> For example the version number v24.628.M.2111 tells me that:
>
> - The blog was last updated in 2024.
> - There have been 628 updates so far this year.
> - The most recent update involved multiple changes on November 21st.
> 
> <cite>https://rishikeshs.com/blog-version/</cite>

Versioning as Communication

> Like I said, versioning schemes exists primarily as communication tools. If
> you don't use SemVer, your users need to read the changelog entry for every
> single version they're upgrading between. That's a lot of work
> 
> <cite>https://xavd.id/blog/post/versioning-as-communication/</cite>


Blogging with Version Control

> In regards to a sorting algorithm, you would need to convert this version
> number formatting to a system whereby the dot seperators are temporarily
> removed, and the version numbers can be sorted. Something like the following
> JavaScript would work:
> 
> <cite>https://willdarwin.com/writing/vcs</cite>

Semantic Versioning for Papers: A Manifesto

> In writing the current paper I’m working on, I have decided to adopt a
> semantic versioning scheme for each draft of the paper.
>
> <cite>https://ericmjl.github.io/blog/2015/4/3/semantic-versioning-for-papers-a-manifesto/</cite>
