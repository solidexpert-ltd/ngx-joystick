# @solidexpert/ngx-joystick

NgxJoystick is an Angular joystick component. It is a wrapper around the [nipplejs](https://yoannmoi.net/nipplejs/) library providing joystick functionality to your Angular application.

Maintained by [solidexpert-ltd](https://github.com/solidexpert-ltd/ngx-joystick).

Upstream project: [https://github.com/wweitzel/ngx-joystick](https://github.com/wweitzel/ngx-joystick) (archived). Copyright remains with the original authors; see [LICENSE](LICENSE).

## Installation

```bash
npm install @solidexpert/ngx-joystick
```

Peer dependencies: `@angular/core` and `@angular/common` `^22.0.0`.

## Example usage

Import `NgxJoystickModule` in your module:

```typescript
import { NgxJoystickModule } from '@solidexpert/ngx-joystick';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    NgxJoystickModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

```html
<ngx-joystick
  [options]="staticOptions"
  (start)="onStart($event)"
  (move)="onMove($event)"
  (end)="onEnd($event)">
</ngx-joystick>
```

```typescript
import { JoystickEvent } from '@solidexpert/ngx-joystick';
import { JoystickManagerOptions } from 'nipplejs';

staticOptions: JoystickManagerOptions = {
  mode: 'static',
  position: { left: '50%', top: '50%' },
  color: 'blue',
};

onMove(event: JoystickEvent) {
  console.log(event.data);
}
```

`options` is a nipplejs `JoystickManagerOptions` object. Outputs are `move`, `start`, `end`, `dir`, `dirUp`, `dirDown`, `dirLeft`, `dirRight`, `plain`, `plainUp`, `plainDown`, `plainLeft`, and `plainRight`. Each emits a `JoystickEvent` with nipplejs `event` and `data`.

## License

MIT. Copyright (c) 2019 Wesley Weitzel.
