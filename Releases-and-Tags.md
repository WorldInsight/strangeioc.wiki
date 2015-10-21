# Releases

we actually don't have "releases"

That's because we "forked" this internal long time ago and most of our code is based on an old develop / master branch version. At the moment, we use some [Tags](#tags)

# Tags
referring to https://github.com/WorldInsight/strangeioc/tags we have a bunch of tags

from the forked / main repository at https://github.com/strangeioc/strangeioc :
* [v0.6.0](https://github.com/WorldInsight/strangeioc/releases/tag/v0.6.0)
* [v0.6.1](https://github.com/WorldInsight/strangeioc/releases/tag/v0.6.1)

a tag where a tag should be (imho) at the base repo
* [v0.7.0 (assumedOfficialRelease)](https://github.com/WorldInsight/strangeioc/releases/tag/v0.7.0_assumedOfficialRelease)

some custom tags to flag certain (temp / unfinished / unclear) project and merge points:
* [inuse](https://github.com/WorldInsight/strangeioc/releases/tag/inuse)
that's what we are currently working with in production
it's not branch [woi/develop](Branches#woidevelop) since it includes a revert patch [b0225e1e](https://github.com/WorldInsight/strangeioc/commit/b0225e1eda28f5ecaebe07c8fefaee557ed7407a) that has been accidentially crept into our production usage code ... nobody knows why, see [issue #1](https://github.com/WorldInsight/strangeioc/issues/1) plus the changes that are not yet finished in the feature branch [feature/GenericAttributeScanner](Branches#featureGenericAttributeScanner), see `experimentaltip`

* [stabletip](https://github.com/WorldInsight/strangeioc/releases/tag/stabletip)
that's where we should stand in current development, since we don't have real releases yet

* [experimentaltip](https://github.com/WorldInsight/strangeioc/releases/tag/stabletip)
typically marks testing merge points where the latest feature is tested, mostly merged with other hotfixes that aren't tracked / finished yet. This allows you to test / have a look on the latest development that someday hopefully will get into [woi/develop](Branches#woidevelop) and therefor tagged as the next `stabletip`