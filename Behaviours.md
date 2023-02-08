Behaviours are scripts which run inside game objects.

Those can for example receive user input, control player positions, react on physics event and whatever else you can think of.

Each behaviour has a lot of methods you can override to control the game object.

* `awake`: Is called when the script gets added to a behaviour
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

        getGameObject().getBody().createFixture(fixtureDef);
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
        var position = getGameObject().getBody().getPosition();

        getGameObject().getBody().applyLinearImpulse(0.1f * (moveToRight ? -1 : 1), 0, position.x, position.y, true);
    }

    @Override
    public void update() {
        var position = getGameObject().getBody().getPosition();

        System.out.println("Position: " + position);
    }
}
```

Those scripts would add a rectangle fixture to the game objects body and move it constantly to the right or left.

