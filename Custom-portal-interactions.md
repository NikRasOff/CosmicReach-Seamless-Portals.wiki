Just like entity rendering, portal interactions with entities can be customized.

## How to do it
### Setting up
Firstly, download the jar of Seamless Portals and place it somewhere in your project.

Then, add this line in your build.gradle in the dependencies section:

`mod files('<path to the previously mentioned jar here>')`

If everything is done correctly, upon reloading gradle, the jar should appear as an external library

### Entity renderers
For each entity you want to add a custom solver to, create a class implementing `IPortalInteractionSolver`.

Within the class, there can be these functions:

- `solveForPortal(Zone zone, Entity entity, float deltaTime, Portal interactingPortal)`

Solves interactions for one portal

- `solveForAllPortals(Zone zone, Entity entity, float deltaTime)`

Solves interactions for all portals, typically by calling `solveForPortal` on each of them. This one is already implemented by default.

### Entrypoint

In puzzle.mod.json, add an entrypoint "portalInteractionSolver" with a class implementing `IPortalSolverInitialiser`

In the class, add a method `initPortalInteractionSolvers()`, in which you need to call `registerPortalInteractionSolver(Class<? extends Entity> clazz, IPortalInteractionSolver solver)` for every custom solver class created previously.

