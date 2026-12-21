# 0026. A Sylius version is dropped once it no longer receives security fixes

- Status: accepted
- Date: 2026-12-21

## Context

Sylius stops fixing a minor version while shops may still run it. Security advisories then stay open
on that version for good, and Composer refuses to install it by default: the continuous integration
only kept testing Sylius 2.1 by turning that refusal off. Its dependencies keep moving, their
security releases included, and one of them can break a screen of Sylius itself with nobody left to
repair it.

Supporting such a version would mean promising that the plugin works on a shop that cannot be both
up to date and working.

## Decision

The plugin supports the Sylius versions that receive security fixes. When one no longer does, the
next minor release of the plugin raises its Sylius requirement; it does not wait for a major version.

Sylius 2.1 is dropped on that ground.

## Consequences

- A shop on a dropped version keeps the last plugin release that supports it: Composer does not offer
  it the next ones, so nothing breaks on update.
- That shop receives no further plugin fix until it upgrades Sylius.
- Raising the requirement is not a break of the public contract: no route, hook, role, grid or
  service changes.
- This is not a cap: the requirement stays open upwards.
