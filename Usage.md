# Canvas Sample

```component.ts
import quiness, { IComponent } from 'quiness'

export default class Component extends quiness.Component implements IComponent {
  public draw (context: CanvasRenderingContext2D) {
    if (this.visible) {
      this.drawBorder(context)
    }
  }

  public drawBorder (context: CanvasRenderingContext2D) {
    context.beginPath()
    context.moveTo(this.x, this.y)
    context.lineTo(this.x + this.width, this.y)
    context.lineTo(this.x + this.width, this.y + this.height)
    context.lineTo(this.x, this.y + this.height)
    context.closePath()
    context.stroke()
  }
}
```

```container.ts
import quiness from 'quiness'
import Component from './component'

export default class Container extends quiness.Container(Component) {
  public readonly components: Component[] = []
  public draw (context: CanvasRenderingContext2D) {
    super.draw(context)
    if (this.visible) {
      this.components.forEach((component: Container | Component) => component.draw(context))
    }
  }
}
```

```container-box.ts
import quiness from 'quiness'
import Container from './container'

export default class ContainerBox extends quiness.Layouter(Container) {
  constructor (id: string) {
    super(id)
    this.style.layout = 'verticalBox'
    this.style.alignItems = 'top'
    this.style.justifyContent = 'left'
  }
}
```
