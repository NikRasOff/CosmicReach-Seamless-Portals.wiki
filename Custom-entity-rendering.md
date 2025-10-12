You want your mod that adds custom entities to work with portals but the entities render all weird when seen through a portal? 

Well then this page is for you!

## How to do it
### Setting up
Firstly, download the jar of Seamless Portals and place it somewhere in your project.

Then, add this line in your build.gradle in the dependencies section:

`mod files('<path to the previously mentioned jar here>')`

If everything is done correctly, upon reloading gradle, the jar should appear as an external library

### Entity renderers
For each entity you want to add a custom renderer to, create a class implementing `IPortalEntityRenderer`.

Within the class, there can be these functions:

- `render(Entity entity, Camera renderCamera)`:

This function actually renders the entity and is mandatory.

- `renderDuplicate(Entity entity, Camera renderCamera, Portal portal)`

This function renders a duplicate of the entity on the other side of the portal. It is mandatory.

- `renderSliced(Entity entity, Camera renderCamera, Portal portal)`

This function renders the entity as sliced, showing only part of it. It is mandatory.

- `renderDuplicateSliced(Entity entity, Camera renderCamera, Portal portal)`

This function renders the duplicate of the entity as sliced. It is mandatory.

- `advanceAnimations(Entity entity)`:

This function is not mandatory and you most likely won't need it. It is called at the very end, after everything has been rendered. It is meant to advance animations.

### Entrypoint

In puzzle.mod.json, add an entrypoint "portalEntityRender" with a class implementing `IPortalEntityRendererInitialiser`

In the class, add a method `initPortalEntityRenderers()`, in which you need to call `registerPortalEntityRenderer(Class<? extends Entity> clazz, IPortalEntityRenderer entityRenderer)` for every custom rendering class created previously.