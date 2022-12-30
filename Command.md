Commands define top-level instructions that a user can issue to your command line tool to make it do something. Commands are typically specified as the first (non-flag) argument to your CLI, like so:

```
fakecli --some-flag commandname
```

Commands are registered before calling `StrictArgs::parse()`, and _command listeners_ may be added which will be called when a command is successfully run by the user. See the Command Listener section of the API docs for more information on command listeners. At least one command is _required_ to make StrictArgs work correctly.

## Registering a Command

A command can be registered on any instance of `StrictArgs` by calling `StrictArgs::registerCommand()` with a command config:

```typescript
import {StrictArgs, CommandConfig} from "strict-args";

const args = new StrictArgs(/* ... */);
args.registerCommand({
  name: "mycommand",
  description: "A good command.",
});
```

A command config has the following options:

| Property | Type | Required? | Description |
| -------- | ---- | --------- | ----------- |
| `name` | `string` | Required | The name of the command. Used when registering command listeners and as the text the command line user will type to invoke this command. |
| `description` | `string` | Required | A description of the command. Will be printed when help information is displayed, such as when the user runs `yourcli help <commandname>`. |
| `longDescription` | `string` | Optional | A longer description of the command, only visible in full help text. If no long description is provided, falls back to the description. |
| `syntaxHint` | `string` | Optional | An optional hint that appears in help text (like `"start <server_name>"`) which indicates to the user how to use this command properly. If not provided, falls back to an auto-generated hint. |
| `flags` | `FlagConfig[]` | Optional | Defaults to an empty list. A set of flags only relevant to this command. These will be parsed during runtime if the command line user specifies this command. See the API docs on `Flag` for more information on `FlagConfig`. |
| `allowArguments` | `boolean` | Optional | Defaults to false. If true, allows loose arguments to persist after flag parsing is complete. These loose arguments can be accessed with `Command::getArgs()`. Loose additional flags will still cause an error. |

## Method: addFlag()

`addFlag(flag: Flag)`

Adds a flag to the list of flags that are associated with this command.

**Note:** This will _not_ parse the flag if flags have already been parsed. `StrictArgs::parse()` must be run again after this is added for the flag presence to reflect correctly.

```typescript
import {Flag} from "strict-args";

myCommand.addFlag(new Flag({
  name: "some-flag",
  description: "A new flag.",
});
```

## Method: getArgs()

`getArgs(): string[]`

Returns a list of loose, non-flag arguments passed during runtime. These are only available if `allowArguments` is set for this command. If `allowArguments` is not set, this method will throw.

```typescript
myCommand.getArgs();
```

## Method: getFlagValue()

`getFlagValue(flagName: string): string`

Retrieves the associated value for the flag with the given name. The flag must have `FlagType.PROPERTY` or this will throw. If the provided flag name isn't valid, this will throw.

If args haven't been parsed yet, or the relevant flag wasn't provided, this returns the default value for that flag.

```typescript
myCommand.getFlagValue("some-flag");
``` 

## Method: parse()

`parse(args: string[])`

Given a raw array of args from the command line, parses them and (assuming they are valid) updates the presence and values of flags. Also retrieves loose args if `allowArguments` is set to `true` for this command.

**Note:** This `parse()` assumes that this command's name has been stripped from the args before parsing. Prefer `StrictArgs::parse()` where possible over this.

```
myCommand.parse(["value", "--flag"]);
```