# Guide: Writing gdbw plugins



This guide is split into a few key sections:
- [Commands vs Libraries](#commands-vs-libraries)
- [VSCode Setup](#vscode-setup)
- [Your First Plugin](#your-first-plugin)
- [Your First Library]() TODO

## Commands Vs Libraries

Plugins in gdbw are composed of a single `.lua` file and are located in `/plugins`. There are two types of plugins, `Command` and `Library`. The differences are explained below:

**Commands**
- Called directly from debugger prompt
- Are listed by `help`
- Should **not** be referenced by other commands

**Libraries**
- Called by commands internally
- Are **not** listed by `help`
- Exist to be referenced by other commands (e.g. `colour.lua` is a library)

## VSCode Setup

Install the `Lua` extension by `sumneko`. This extension will automatically recognise the binding type definitions `/plugins/shared/`, making your life much easier during the development process. The extension can be found here https://marketplace.visualstudio.com/items?itemName=sumneko.lua

When working on plugins, open the `plugins` FOLDER in visual studio, this ensures you will have type hints. Your workspace should look like this:
<img width="996" height="476" alt="image" src="https://github.com/user-attachments/assets/c13246ee-fe5c-48be-abf8-8572b3b4b247" />

Your intellisense should now have the bindings supported!  
<img width="791" height="221" alt="image" src="https://github.com/user-attachments/assets/4a706412-3d88-4919-9b58-44cb0272e3e3" />

## Your First Plugin

We're going to write a simple plugin which prints out the instruction pointer, with support for both 32 & 64-bit targets.

First, create a file called `instructionpointer.lua` in `plugins/`, and write the following boilerplate inside:
```lua
instructionpointer = {
    iscommand=true;
    alias={"instructionpointer", "ip"};
    help="usage: instructionpointer";
}

function instructionpointer:parseargs(args)
    local parser = ArgumentParser;
    parser:init("instructionpointer", "display the instruction pointer", false)
    return parser:ParseArgs(args)
end

function instructionpointer:command(args)
    local namespace = instructionpointer:parseargs(args)
    if namespace == nil then return end
end
```

This is the minimum requirement for any gdbw `Command`. Let's break this down:

The `instructionpointer` table we see at the beginning of the file defines a new plugin with the following properties:
- `iscommand=true` - this is a command plugin
- `alias` - names the user can use to call this command (e.g. c/continue for the continue command)
- `help` - this is usage information displayed by the `help` command. Do not confuse this with the argparse help string

Then we have the `instructionpointer:parseargs` and `instructionpointer:command` functions.
- `instructionpointer:command` - command entrypoint
- `instructionpointer:parseargs` - required by `help` command

If we were to now run gdbw and check `help`, we see our command!  
<img width="448" height="287" alt="image" src="https://github.com/user-attachments/assets/c481ea5a-a266-4ad3-84f4-b60507bd9525" />

However, the command is not very useful in its current state, let's grab the instruction pointer and print it. This will be broken down into three steps:
1. Get the target architecture (so we can grab the correct registers)
2. Retrieve the instruction pointer register (rip/eip)
3. Print to the user

To get the instruction pointer, we can use the `Is64BitTarget` and `GetContext<32|64>` bindings like so:
```lua
local ip = 0
if Is64BitTarget() then
    ip = GetContext64().rip
else
    ip = GetContext32().eip
end
```

Now to print it to the user we _could_ just `print(ip)`, but we can also use `printf` to make that look cleaner!
```lua
printf("Instruction pointer: %s%s%s", colour.RED, address2hex(ip), colour.DEFAULT)
```

Putting this all together we have the following final plugin
```lua
instructionpointer = {
    iscommand=true;
    alias={"instructionpointer", "ip"};
    help="usage: instructionpointer";
}

function instructionpointer:parseargs(args)
    local parser = ArgumentParser;
    parser:init("instructionpointer", "display the instruction pointer", false)
    return parser:ParseArgs(args)
end

function instructionpointer:command(args)
    local namespace = instructionpointer:parseargs(args)
    if namespace == nil then return end

    local ip = 0
    if Is64BitTarget() then
        ip = GetContext64().rip
    else
        ip = GetContext32().eip
    end
    
    printf("Instruction pointer: %s%s%s", colour.RED, address2hex(ip), colour.DEFAULT)
end
```

Done! That's your first plugin :)  
<img width="375" height="42" alt="image" src="https://github.com/user-attachments/assets/bb48aea1-42a2-4cfc-afc4-9d1e55354f0a" />




