This page indexes the version-to-version upgrade guides for modules. Each guide lists breaking changes and the steps to move your code forward. Start with the guide for the version you are leaving.

## Guides

| From → To | What changed | Guide |
| --- | --- | --- |
| v4.x → v5.0 | The attribute-based command inbox is replaced by explicit inbox and outbox modules with stable contracts and role-split stores. Descriptor and open generic failures now throw typed exceptions. The solution moved to `modules.slnx`. | [Migration Guide v5](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v5) |
| v3.x → v4.0 | The library became DI-agnostic with container-specific extension packages. Event mediation gained `[HandlerPriority]` and concurrency controls. Several interfaces and properties were renamed. | [Migration Guide v4](https://github.com/litenova/LiteBus/wiki/Migration-Guide-v4) |

## Upgrading across more than one major version

Apply the guides in order, oldest first. A v3 application moving to v5 follows the v4 guide, builds and tests, then follows the v5 guide. Do not skip the intermediate guide: v5 assumes the package and naming changes from v4 are already in place.

## Next

If you are already on v5, the [Cheat Sheet](https://github.com/litenova/LiteBus/wiki/LiteBus-Cheat-Sheet) is the fastest reference for the current API.
