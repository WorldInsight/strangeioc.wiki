see all at https://github.com/WorldInsight/strangeioc/branches

The base idea is
* to not copy all branches from the origin [strangeioc/strangeioc](https://github.com/strangeioc/strangeioc) repository
* we need our own "develop" branch that might be "tainted" with features that are not official, not yet released or even declined
* we need to make clear where did we start from and what has been changed
* use git-flow workflow for development of our fork, i.e. dev is dev, feature is forked from dev, master has stable releases that are stabilized / bugfixed prior release in release branches and after release patch-fixed by hotfixes only unless a new release comes in
* if we will port features back to the current development in [strangeioc/strangeioc](https://github.com/strangeioc/strangeioc) repository, we need seperate cloned branches from the origin where pull requests will be rebased on / merged to :hand: this is not done yet

# branches of active development

## `woi/develop`
:warning: currently not maintained clearly, see [issue #1](https://github.com/WorldInsight/strangeioc/issues/1) and what is said about the tags in [[Releases and Tags]]

## `feature/CrossContext_injection_and_binding`
:warning: includes a not-develop-merged reverse patch at the tip: see -[issue #1](https://github.com/WorldInsight/strangeioc/issues/1)- public [issue #189](https://github.com/strangeioc/strangeioc/issues/189)

canceled for 

## `feature/GenericAttributeScanner`
That's our main "feature" branch where most of work and the most thing of interest is in.

We found, that the [ImplicitBinder] has lots of "Spaghetti Code". We all love Bolognese, but not at work, you know, the red and brown patches that smells :=)
In addition, we liked to extend the framework with some more helpful annotations, so we had the choice to
* cook more Spaghetti
* clean up, cook something that is expandable, splitted in good maintainable chunks and reasonable to understand how it works

more documentation on it coming up ... stay tuned .. or have a look in the feature branch ;)

## `feature/nulldata_signal_and_basecommand_errorhandling`

# informational branches only
## `forked/dev`
is someway more a tag, this was the equivalent tip on [strangeioc](https://github.com/strangeioc/strangeioc)/[dev](https://github.com/strangeioc/strangeioc/tree/dev) set at [@3e41d857](https://github.com/WorldInsight/strangeioc/commit/3e41d8572732b4f24d80419041165c990d41ec70) to [strange-core](https://github.com/strangeioc/strange-core)/dev [@a835b3ee](https://github.com/strangeioc/strange-core/commit/a835b3ee3cc8fb5df1d522733b19ed46ba88fc5b) where our internal fork was based on prior we checked strange-core is not for maintenance but an unreasonable copy of [strangeioc/strangeioc/tree/master/StrangeIoC/scripts/strange](https://github.com/strangeioc/strangeioc/tree/master/StrangeIoC/scripts/strange)

## `forked/master`
just to be clear: same as for `forked/dev`. It actually marks / represents the [strangeioc/master](https://github.com/strangeioc/strangeioc/tree/master) tip at the time we began to fork internal from [strange-core](https://github.com/strangeioc/strange-core)