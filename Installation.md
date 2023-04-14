gdx-UnBox2D is available via maven or gradle, and provided via jitpack.io.

0. Make sure that you have [Box2D](https://libgdx.com/wiki/articles/dependency-management-with-gradle#box2d-gradle) or [Dyn4j](https://github.com/lyze237/gdx-Dyn4j#libgdx-installation-instructions) and [ShapeDrawer](https://github.com/earlygrey/shapedrawer) installed.

1. Open or create `gradle.properties` in the root folder of your project, add the following line:
```properties
gdxUnBox2dVersion=VERSION
```
Check [JitPack](https://jitpack.io/#lyze237/gdx-UnBox2D) for the latest version and replacew `VERSION` with that one.

2. Add the JitPack repo to your build file.
```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

3. Add the library to the core module inside your `build.gradle` file.
```gradle
project(":core") {
    // ...

    dependencies {
        // ...
        implementation "com.github.lyze237:gdx-UnBox2D:$gdxUnBox2dVersion"
    }
}
```

## Html/Gwt Project

1. Add the gradle dependency to your html module:
```gradle
implementation "com.github.lyze237:gdx-UnBox2D:$gdxUnBox2dVersion:sources"
```

2. Inherit the `.gwt.xml` file
```xml
<inherits name="dev.lyze.gdxUnBox2d"/>
```