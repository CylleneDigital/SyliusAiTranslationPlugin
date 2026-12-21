# Upgrade guide

This file lists, version by version, what has to change in a project already using the
plugin.

The plugin plugs two screens into the Sylius back office through routes, Twig hooks and a menu
entry, guards them with dedicated roles, and re-points the engine's host-facing interfaces at its
Sylius adapters: a compatibility break (a renamed route or hook, a changed role or permission, a moved template)
can silently drop a host's override or lock its admins out of the screens. Every break must
therefore be written here before it is released, together with the exact steps to carry out.

The engine has its own guide:
[`cyllene-digital/ai-translation-bundle`](https://github.com/CylleneDigital/AiTranslationBundle/blob/main/UPGRADE.md).

## 1.3.0

- Sylius 2.1 is no longer supported: it does not receive security fixes any more. The plugin requires
  Sylius 2.2 or later. A shop on Sylius 2.1 stays on the 1.2 releases until it upgrades Sylius, by
  following the Sylius upgrade guide. Nothing else changes: no migration, no asset to rebuild, no
  configuration to change.
