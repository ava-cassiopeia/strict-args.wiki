StrictArgs is the main entrypoint for a command line tool's code. To use this library correctly, a StrictArgs instance must be constructed and flags and commands must be registered on that instance.

To see this all put together, see [the Quickstart guide](https://github.com/ava-cassiopeia/strict-args/wiki#quickstart).

## constructor

`constructor(name: string, description: string|null = null, throwErrors = false)`

Constructs an instance of StrictArgs which can be used to register commands, flags, and parse args. The name provided in this constructor should match how the command line user invokes the command line tool, ie. if the tool is `my-cli` the name should be `my-cli`.

If `throwErrors` is set to true, errors won't be printed out via `console.error` but instead thrown as generic `Error`s. This is mostly useful for unit tests.

```typescript
const args = new StrictArgs("fake", "A tool that does something.");
```

## Method: registerCommand()

`registerCommand(config: CommandConfig): Command`

Registers a command matching the provided `CommandConfig`, returning the newly registered command.

```typescript
args.registerCommand({
  name: "start",
  description: "Start the webserver at port 8080.",
});
```

## Method: registerGlobalFlag()

`registerGlobalFlag(config: FlagConfig): Flag`

Registers a flag matching the provided `FlagConfig`, returning the newly registered flag. Must have a globally unique flag name.

```typescript
args.registerGlobalFlag({
  name: "my-flag",
  description: "Enables some behavior.",
});
```

## Method: addCommandListener()

`addCommandListener(commandName: string, makeListener: (args: StrictArgs) => CommandListener)`

Registers an implementation of a `CommandListener` to listen for when the command specified by the command name is invoked by the command line user.

```typescript
args.addCommandListener("start", (a) => new StartCommandListener(a));
```

## Method: beforeCommand()

`beforeCommand(callback: (args: StrictArgs) => void)`

Registers a callback to be called _after_ parsing is complete but before command listeners are notified. Useful when setting up global data using global flags.

```typescript
args.beforeCommand((args) => {
  // read things like args.globalFlags
});
```

## Method: getFlagValue()

`getFlagValue(flagName: string): string`

Returns the value of the specified flag, or the default value if that flag doesn't exist or hasn't been parsed yet. If the provided name isn't a valid global flag's name this method will throw.

```typescript
args.getFlagValue("my-flag");
```

## Method: parse()

`parse(args: string[])`

Given a list of command line args, attempts to parse those arguments. This involves:

  - checking for global flags
  - identifying the currently running command
  - notifying command listeners if no errors occur

```typescript
args.parse(process.argv);
```