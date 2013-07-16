# Problem
The execution of plugin hooks needs to be order-able beyond mere phase buckets. This will be configurable on a per-project bases, but that should be the the exception, not the rule. Plugins should be intelligent enough to make ordering (usually) automatic.

## Sidestep?
Would this problem go away if there were just more granular phases? probably not.

# Examples
Plugins that would need to be run before or after other plugins *within a phase*
- ??? sauce / tunneling / qunit ?

# Proposed solutions

## Weights (currently implemented)
Lower weights get executed first.

## "runs before" or "runs after"
Plugin indicates a specific plugin or class of plugins before or after which it should be run
