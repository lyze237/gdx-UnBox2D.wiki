Behaviours are scripts which run inside game objects.

Those can for example receive user input, control player positions, react on physics event and whatever else you can think of.

Each behaviour has a lot of methods you can override to control the game object.

* `awake`: Is called when the behaviour gets added to a game object
* `start`: Is called the first frame the game object acts and is enabled
* `fixedUpdate`: Is used for physics steps, decoupled from frame rate and therefore runs at a constant speed on its own
* `update`: Is called every frame
* `lateUpdate`: Is called every frame after update
* `onCollisionPreSolve`
* `onCollisionPostSolve`
* `onCollisionEnter`: Is called the first frame a collision occures 
* `onCollisionStay`: Is called continuiously as long the collision occures
* `onCollisionExit`: Is called when the collision finishes
* `render`: Used to draw something with a Batch every frame
* `debugRender`: Used to draw something with a ShapeDrawer every frame
* `onEnable`: Gets called when the object gets enabled
* `onDisable`: Gets called when the object gets disabled
* `onDestroy`: Gets called when the object gets destroyed

## Important: [There's a detailed description in the javadoc for every method, please check that out.](https://lyze237.github.io/gdx-UnBox2D/dev/lyze/gdxUnBox2d/Behaviour.html)

---

UnBox2D renders behaviours based on a render order, you can overwrite the order by overwriting the `getRenderOrder` method in a Behaviour. The higher the number returned, the later the behaviour gets rendered.

### Example

Two simple behaviours could look like this:

```java
public class SetupPlayerBehaviour extends BehaviourAdapter {
    public SetupPlayerBehaviour(GameObject gameObject) {
        super(gameObject);
    }

    @Override
    public void start() {
        var shape = new PolygonShape();
        shape.setAsBox(0.5f, 0.5f);

        var fixtureDef = new FixtureDef();
        fixtureDef.shape = shape;

        getGameObject().getBehaviour(Box2dBehaviour.class).getBody().createFixture(fixtureDef);
        shape.dispose();
    }
}
```

```java
public class MoveBehaviour extends BehaviourAdapter {
    private final boolean moveToRight;

    public MoveBehaviour(boolean moveToRight, GameObject gameObject) {
        super(gameObject);

        this.moveToRight = moveToRight;
    }

    @Override
    public void fixedUpdate() {
        var position = getGameObject().getBehaviour(Box2dBehaviour.class).getBody().getPosition();

        getGameObject().getBehaviour(Box2dBehaviour.class).getBody().applyLinearImpulse(0.1f * (moveToRight ? -1 : 1), 0, position.x, position.y, true);
    }

    @Override
    public void update(float delta) {
        var position = getGameObject().getBehaviour(Box2dBehaviour.class).getBody().getPosition();

        System.out.println("Position: " + position);
    }
}
```

Or for the Box2D version
```java
public abstract class CreateFixtureBehaviour extends BehaviourAdapter<Box2DGameObject> {
    @Getter private Fixture fixture;
    @Getter(AccessLevel.PROTECTED) private final FixtureDef fixtureDef;

    /**
     * Creates a fixture in awake.
     * 
     * @param gameObject The game object to attach to.
     */
    public CreateFixtureBehaviour(Box2DGameObject gameObject) {
        this(new FixtureDef(), gameObject);
    }

    /**
     * Creates a fixture in awake.
     * 
     * @param fixtureDef The fixture definition to use as template.
     * @param gameObject The game object to attach to.
     */
    public CreateFixtureBehaviour(FixtureDef fixtureDef, Box2DGameObject gameObject) {
        super(gameObject);

        this.fixtureDef = fixtureDef;
    }

    protected void createAndAttachFixture(Shape shape) {
        fixtureDef.shape = shape;

        fixture = getGameObject().getBehaviour(Box2dBehaviour.class).getBody().createFixture(fixtureDef);
        shape.dispose();
    }
}
```

Those scripts would add a rectangle fixture to the game objects body and move it constantly to the right or left.
