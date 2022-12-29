A flag represents a command line argument that starts with dashes. A flag can be a `FLAG` or a `PROPERTY`. `FLAG`s only have a presence or lack thereof. `PROPERTY`s have presence and a value.

`FLAG`s start with two dashes, ex: `--my-flag` \
`PROPERTY`s start with one dash and the value may be specified with a space or an `=`, ex: `-my-prop=value` or `-my-prop value`

Flags can be global&mdash;ie. applying to all commands within your command line tool&mdash;or local to a command.

## Registering a Flag

Flags can be registered globally by providing a `FlagConfig` to `StrictArgs::registerGlobalFlag()`:

```typescript
import {Flag, StrictArgs, FlagType, FlagConfig} from "strict-args";

const args = new StrictArgs(/* ... */);
args.registerGlobalFlag({
  name: "my-global-flag",
  description: "When present, enables some feature.",
  type: FlagType.FLAG,
});
```

Flags can also be registered locally on a command by providing a list of `FlagConfig`s to a command's `CommandConfig`:

```typescript
import {Flag, StrictArgs, FlagType, FlagConfig, CommandConfig} from "strict-args";

const args = new StrictArgs(/* ... */);
args.registerCommand({
  name: "start",
  description: "Start the webserver.",
  flags: [
    {
      name: "port",
      description: "Optional, defaults to 8080. The port to run the webserver on.",
      default: "8080",
      type: FlagType.PROPERTY,
    }
  ]
});
```

Anytime a flag is registered, a `FlagConfig` (not a full `Flag`) is passed. `FlagConfig`s have the following options:

| Name | Type | Required? | Description |
| ---- | ---- | --------- | ----------- |
| `name` | `string` | Required | The name of the flag. This is the name the command line user will need to specify in order to invoke this flag. |
| `description` | `string` | Required | A description of this flag, rendered in various auto-generated help texts that StrictArg creates. |
| `required` | `boolean` | Optional | Defaults to false. If true, StrictArgs will notify the user that flag is required and will stop execution. |
| `type` | `FlagType` | Optional | Defaults to `FlagType.FLAG`. The type of flag this is, which determines whether this flag supports a value or not. |
| `default` | `string` | Optional | Defaults to an empty string. This is the default value to be returned if this flag isn't present or hasn't been parsed yet. |

## Method: isPresent()

`isPresent(): boolean`

Returns true if this flag was present in the args invocation. This will always return false before `parse()` is called.

```typescript
if (myFlag.isPresent()) return myFlag.get();
```

## Method: get()

`get(): string`

Returns the value of this flag, or this flag's default if the flag isn't present or hasn't been parsed. Throws if this flag is not a `PROPERTY` (only `PROPERTY` flags have values).

```typescript
myFlag.get();
```

## Method: setPresence()

`setPresence(value: string|null = null)`

Sets the presence of this flag to present. If this flag is a property, a value *must* be provided. Especially useful for unit tests.

**Note:** Prefer to let parsing set the presence of flags where possible.

```typescript
myFlag.setPresence();
// or:
myFlag.setPresence("some value");
```

## Method: parse()

`parse(args: string[]): string[]`

Attempts to parse out this flag from the provided args. Returns the provided args sans this flag (and its value, if it exists).

**Note:** Prefer `Command::parse()` or `StrictArgs::parse()` to this parse where possible.

```typescript
myFlag.parse(["--my-flag"]);
```

## Method: getPrefix()

`getPrefix(): string`

Returns the leading dashes that are used to form this entire flag.

```typescript
myFlag.getPrefix();
```

## Method: getFullName()

`getFullName(): string`

Returns the full name of the flag&mdash;with preceding dashes&mdash;that the command line user is expected to use to specify this flag.

```typescript
myFlag.getFullName();
```