## HOOK_TO(x, y)

- Hooks x->y without any special things 
- Used when the hook has a different name than the original
- Mostly useful for variables, where we cannot have a wrapper

## HOOK_DIRECT(x) 

- hooks `x` to `__hybris_hook_x` but if it's a release build it will be hooked to `x` in glibc instead.

## HOOK_INDIRECT(x)

- hooks to `__hybris_hook_x` in release and debug builds

## HOOK_DIRECT_NO_DEBUG(x)

- hooks x to x in release and debug builds
- used when we haven't created a __hybris_hook_x yet or is not required to have one.

## From IRC:

```
16:46 <krnlyng> these macros might not have the best names xD, but HOOK_TO(x, y) hooks x->y without any special things (used when the hook has a different name than the original, mostly useful for variables..., where we cannot have a wrapper), HOOK_DIRECT(x) hooks x to __hybris_hook_x but if it's a release build it will be hooked to x instead. and HOOK_INDIRECT(x) hooks to __hybris_hook_x in release and debug builds and HOOK_DIRECT_NO_DEBUG(x)
16:46 <krnlyng> hooks x to x in release and debug builds (this is used when we haven't created a __hybris_hook_x yet, i.e. when it's not required to have one
```
