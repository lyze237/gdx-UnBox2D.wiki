There are a couple behaviours included in the library:

* `Box2dBehaviour`: Creates a Box2d body and attaches it to the physics world.
* Fixture Creation
    * `CreateBox2dBoxFixtureBehaviour`: Creates a box fixture in awake and attaches it to the body of the game object
    * `CreateBox2dCircleFixtureBehaviour`: Creates a circle fixture in awake and attaches it to the body of the game object

* `Dyn4jBehaviour`: Creates a Dyn4j body and attaches it to the physics world. (Note, once you've attached Fixtures you need to set the mass of the body)