# Architecture

Preserve the project's layout. Where it uses domain-driven or hexagonal (ports and adapters) architecture, keep
dependencies pointing inward:

- **Domain** owns models, policies, errors and ports, with no framework, platform, I/O or outer-layer dependency. Keep
  pure logic synchronous and port-free. Contexts talk through ports and public APIs, never each other's internals.
- **Driving ports** expose use cases; **driven ports** describe what the domain needs from outside. Technology-named
  adapters (`postgres`, `valkey`, `github`) implement ports and translate known failures into domain errors.
- **UI and delivery** (HTTP handlers, CLI commands, MCP tools, components) call injected ports and only map arguments
  and shape answers. An operation is written once and every surface calls it.
- **Composition roots** construct adapters and own lifecycle, listeners, scheduling and top-level logging. Prefer
  constructor or factory injection over service locators and globals.
- New surfaces reuse driving ports; new providers implement driven ports. Shared code lives in its owning layer, not
  in a catch-all `util` or `common` module.

## Testing by layer

Domain with plain unit tests; UI with fake ports; adapters at the technology boundary, including the errors they
return; composition roots with smoke tests; the whole artifact black box through its real host
([Testing](testing.md)).

## Checking boundaries

Check imports and platform globals for isolation, public context boundaries, cycles, cross-surface or
adapter-to-adapter coupling, and construction outside roots. Run the project's boundary checks after moving code.
Document debatable boundaries and intentional exceptions where they live. Add enforcement only when it is in scope.

## Hot paths

- Prefer the dependency's own fast representation over a generic bridge. Converting each item through a generic
  layer (serde into a dynamic value, JSON round trips, building host objects one field at a time through a slow API)
  is often most of the cost; walk the library's own structure and build the target representation directly.
- Avoid per-item overhead: allocation, lookups, boxing and dynamic dispatch per element add up. Hoist what does not
  change per item.
- Keep a handle to data instead of copying it across a boundary when the consumer only reads part of it.
- Measure before and after ([Performance](performance.md)); a "faster" representation that is not measured is a
  guess.
