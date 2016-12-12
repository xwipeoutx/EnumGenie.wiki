# TypeScript

## Generating
```cs
new EnumGenie()
    .SourceFrom.Assembly(typeof(Program).Assembly)
    .WriteTo.File("c:\\temp\\enums.ts", cfg => cfg.TypeScript(ts => ts.Declaration().Description().Descriptor()));
```

## Configuration

Configuration is done through the `TypeScriptWriterConfig` options.  There are three things can be emitted, the **Declaration**, enum **Description** Methods, and full enum **Descriptor**s.  The default is **Everything**, which does all 3.

### Declaration
The enum declaration.
```ts
export enum Status {
    Pending,
    InProgress,
    Complete
}
```

Usage:
```ts
import { Status } from "./enums";

var canComplete = (order.status === Status.Pending);
```

### Description

Generates methods to get descriptions for an enum value

Usage
```ts
import { Status, getStatusDescription } from "./enums";

console.log(getStatusDescription(Status.InProgress));

// > "In Progress"
```

### Descriptor

A structure containing the enum value, name and description.

```ts
export interface IOrderStatusDescriptor { value: OrderStatus; name: string; description: string; }
export var allOrderStatus: IOrderStatusDescriptor [] = [
    { value: OrderStatus.Pending, name: `Pending`, description: `Pending` },
    { value: OrderStatus.InProgress, name: `InProgress`, description: `In Progress` },
    { value: OrderStatus.Complete, name: `Complete`, description: `Complete` }
];
```

Usage
```ts
import { OrderStatus, getOrderStatusDescriptor } from "./enums";

console.log(getOrderStatusDescriptor(OrderStatus.InProgress));

// > { value: 1, name: "InProgress", description: "In Progress" }
```