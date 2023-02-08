As mentioned already, execution order is copied from [Unity's execution order](https://docs.unity3d.com/Manual/ExecutionOrder.html).

The following graph therefore shows a behaviours life cycle:

```mermaid
graph TD
    subgraph Legend
    legendEnabled>Only When Game Object is Enabled]
    legendAlways[Runs Always]
    legendFirst([First time when Game Object got enabled])
    end

    subgraph Initialization
    awake --> onEnable>onEnable] --> start([start])
    end

    start ==> Physics

    subgraph Physics[Physics / Pre Render]
    fixedUpdate>fixedUpdate] --> physicsUpdate>Physics Update] --> onCollisionStay>onCollisionStay] --> fixedUpdate
    end

    onCollisionStay ==> GameLogic

    subgraph GameLogic[Game Logic / Pre Render]
    update>update] --> lateUpdate>lateUpdate] --> adjustRenderOrder
    end

    adjustRenderOrder ==> Render

    subgraph Render
    render>render] --> debugRender>debugRender]
    end

    debugRender ==> Decommissioning

    subgraph Decommissioning [Decommissioning / Post Render]
    onDisable>onDisable] --> onDestroy
    end

    Decommissioning ==> Physics

    style Physics fill:#6c6f6f

    style legendAlways fill:#1d252b
    style awake fill:#1d252b
    style onDestroy fill:#1d252b
    style adjustRenderOrder fill:#1d252b
    
    style legendFirst fill:#150531
    style start fill:#150531
```