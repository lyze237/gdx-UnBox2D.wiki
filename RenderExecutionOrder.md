There are two rather important aspects when it comes to updating and rendering game objects.

Mainly: 
* Render Order: Specifies how late (the higher the number) a Behaviours gets `fixed/late/Updated`.
* Execution Order: 
Specifies how late (the higher the number) a Behaviours gets `debug/Rendered`.

Both can be set individually on a Behaviours instance.

### Differences

There's **one** major difference in both though, and that is that `updates` are completed per game object and `rendering` could jump around between game objects.

This basically means that in `update` **all** of the first game object's behaviours get `updated` (in the specified execution order), then **all** of the second game object's behaviours (in the specified execution order) get `updated` and so on and so forth.

While for `rendering` it could be that the first game object's **behaviour 1** gets `rendered`, then the second game object's **behaviour 1** gets `rendered`, then the first game object's **behaviour 2** gets `rendered`.

Alternatively said we group by all behaviours for each object in `update`, but not group them in `render`.