# Upgrading to 0.8.1

## A hook is a group, not a name

`startup`, `teardown` and the four `worker_` hooks are written with `group:`:

```yaml
    config:
      - group: startup          # was: - name: startup
        template:
          - "ip link set lo up"
```

**The old form still works**, with a warning, so nothing breaks on upgrade. Two
things become possible that were not: **two classes of your own may both write
into one hook**, and **a class of any kind may**, an interface class included.

A block that has to run after the platform's own command says so by naming it,
rather than by picking a number above zero:

```yaml
      - group: worker_deploy
        placed:
          after: [worker_deploy]
```

**A block left at priority 0 in a `worker_` hook is now refused**, because it
sits exactly where the platform's command does and nothing says which runs
first. If you wrote a `worker_` block with no priority, give it `placed:`.

## `depends:` is worked out from what the template reads

A template that embeds `{{ .self_x }}`, or merges `self_x` with `blocks:`, has
already said it needs `x` rendered first. Writing `depends: [x]` as well says it
twice; the key still works and is still checked, so nothing breaks, but it can
go.

## `include_self` does what it says

A `classmembers:` entry iterates the members of the classes it names, and the
object doing the referring is one of them. The flag that excludes it has not
been read since 0.7, so **the referrer has been included whatever you wrote**.

**The default is `false` — the referrer is not among its own members.** If your
topology worked around the old behaviour, take the workaround out. If you want
the referrer included, say `include_self: true`.

> The wiki said the default was `true`. No version has done that.

## Smaller things

- **Blank first and last lines of a gathered block are dropped.** They used to
  become empty lines between blocks — an empty command in a script.
- **`platform:` on a config entry is gone.** It selected which output a config
  belonged to, from a list that never learned about Kathara, and nothing has
  read it since modules arrived in 0.7.
- **Writing into a group nothing sorts is an error**, where the block used to be
  generated and dropped.
- **Blocks of equal priority** come out in the order their classes are declared.
  Past ten config templates on one object they did not.

## See Also

- [Upgrading to 0.8.0](Upgrading-to-0.8) — the changes before these
- [Template Assembly](Template-Assembly) — groups, priority and anchors
- [Module System](Module-System) — what a hook is
