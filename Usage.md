# Canvas Sample

```ts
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