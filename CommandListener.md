Command listeners are classes which implement the interface defined by `CommandListener`. Command listeners may be registered with StrictArgs using `StrictArgs::addCommandListener()` and will be called when commands are successfully invoked by the command line user.

## Registering a Command Listener

To register a command listener, add it using `StrictArgs::addCommandListener` for the relevant command:

```typescript
import {StrictArgs} from "strict-args";

const args = new StrictArgs(/* ... */);
args.addCommandListener("start", (a) => new StartCommandListener());
```

## Implementing a Command Listener

To implement a command listener, extend `CommandListener` and implement the `onCommand(command: Command, args: string[])` method:

```typescript
import {CommandListener, Command} from "strict-args";

export class StartCommandListener extends CommandListener {
  onCommand(command: Command, args: string[]) {
    // do something, like get a flag value:
    command.getFlagValue("my-flag");

    // You can also access the StrictArgs instance processing
    // the command with this.args
    this.args.getFlagValue("global-flag");
  }
}
``` 