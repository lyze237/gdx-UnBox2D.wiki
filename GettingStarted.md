1. Create an instance of the library.

The constructor contains the type of physics world you want to have. Either it's `NoPhysicsWorld()`, `Box2dPhysicsWorld()` or `Dyn4jPhysicsWorld()` or an implementation of your own.

```java
private UnBox unbox = new UnBox<>(new NoPhysicsWorld());
```

2. Create some game objects. You can create new game objects wherever you want, even inside behaviours.
```java
var player = new GameObject(unbox);
var enemy = new GameObject(unbox);
```

3. Create some behaviours
```java
public class FunBehaviour extends BehaviourAdapter { 
    public FunBehaviour(GameObject gameObject) {
        super(gameObject);
    }

    @Override
    public void update(float delta) {
        if (Gdx.input.isKeyJustPressed(Input.Keys.SPACE)) {
            System.out.println("FUN!");
        }
    }
}
```

4. Attach behaviours to your game objects
```java
new FunBehaviour(player);
```

5. Setup your render loop

```java
public void render() {
    ...
    // Step through physics and update loops
    unBox.preRender(Gdx.graphics.getDeltaTime());

    viewport.apply();
    batch.setProjectionMatrix(viewport.getCamera().combined);
    renderer.setProjectionMatrix(viewport.getCamera().combined);
    
    // Render the state
    batch.begin();
    unbox.render(batch);
    batch.end();

    renderer.begin(ShapeRenderer.ShapeType.Line);
    unbox.debugRender(renderer);
    renderer.end();

    // Clean up render loop
    unBox.postRender();
}
```

6. Delete some behaviours and game objects. Note you can do that only inside a behaviour.
```java
var behaviour = player.getBehaviour(FunBehaviour.class);
unBox.destroy(behaviour);

unBox.destroy(enemy);
```