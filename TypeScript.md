Outputs a single TypeScript file with helpful enum helpers.

## Installation

```ps
Install-Package EnumGenie.TypeScript
```

## Generating
```cs
new EnumGenie()
    .SourceFrom.Assembly(typeof(Program).Assembly)
    .WriteTo.File("c:\\temp\\enums.ts", cfg => cfg.TypeScript(ts => ts.Declaration().Description().Descriptor()));
```

## Usage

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

Generates methods to get descriptions for an enum value.

Usage:
```ts
import { Status, getStatusDescription } from "./enums";

console.log(getStatusDescription(Status.InProgress));

// > "In Progress"
```

### Descriptor

A structure containing the enum value, name and description.

```ts
export interface IStatusDescriptor { value: Status; name: string; description: string; }
export var allStatus: IStatusDescriptor [] = [
    { value: Status.Pending, name: `Pending`, description: `Pending` },
    { value: Status.InProgress, name: `InProgress`, description: `In Progress` },
    { value: Status.Complete, name: `Complete`, description: `Complete` }
];

export function getStatusDescriptor(value: Status) {
    switch (value) {
        case Status.Pending:
            return { value: Status.Pending, name: `Pending`, description: `Pending` };
        case Status.InProgress:
            return { value: Status.InProgress, name: `InProgress`, description: `In Progress` };
        case Status.Complete:
            return { value: Status.Complete, name: `Complete`, description: `Complete` };
    }
}
```

Usage:
```ts
import { Status, getStatusDescriptor } from "./enums";

console.log(getStatusDescriptor(Status.InProgress));

// > { value: 1, name: "InProgress", description: "In Progress" }
```