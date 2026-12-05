# @solidexpert/ngx-joystick

<!-- solidexpert-ecosystem-start -->
[![npm version](https://img.shields.io/npm/v/%40solidexpert%2Fngx-joystick?color=cb3837&label=npm)](https://www.npmjs.com/package/@solidexpert/ngx-joystick) [![Docs](https://img.shields.io/badge/docs-docs.solid.expert-3f78e0)](https://docs.solid.expert/library/ngx-joystick) [![Maintained by Solidexpert](https://img.shields.io/badge/maintained%20by-solid.expert-1f2937)](https://solid.expert)

> **Documentation:** [https://docs.solid.expert/library/ngx-joystick](https://docs.solid.expert/library/ngx-joystick) · **npm:** [`@solidexpert/ngx-joystick`](https://www.npmjs.com/package/@solidexpert/ngx-joystick) · **GitHub:** [solidexpert-ltd/ngx-joystick](https://github.com/solidexpert-ltd/ngx-joystick) · **Website:** [solid.expert](https://solid.expert)
<!-- solidexpert-ecosystem-end -->

NgxJoystick is an Angular joystick component. It is a wrapper around the [nipplejs](https://yoannmoi.net/nipplejs/) library providing joystick functionality to your Angular application.

Maintained by [solidexpert-ltd](https://github.com/solidexpert-ltd/ngx-joystick).

Upstream project: [https://github.com/wweitzel/ngx-joystick](https://github.com/wweitzel/ngx-joystick) (archived). Copyright remains with the original authors; see [LICENSE](LICENSE).

## Compatibility

| Angular | Package |
| --- | --- |
| 22.x | `@solidexpert/ngx-joystick` |
| 16.x and older | upstream [`ngx-joystick`](https://www.npmjs.com/package/ngx-joystick) |

## Installation

```bash
npm install @solidexpert/ngx-joystick
```

Peer dependencies: `@angular/core` and `@angular/common` `^22.0.0`. The component uses Zone.js.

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

See `src/app` for a full demo, including the component CSS.

## Demo

https://wweitzel.github.io/ngx-joystick/

## License

MIT. Copyright (c) 2019 Wesley Weitzel.
