# Guide: Writing gdbw plugins

This guide is split into a few key sections:
- [Commands vs Libraries](#commands-vs-libraries)
- [VSCode Setup](#vscode-setup)
- [Your First Plugin](#your-first-plugin)
- [Your First Library](#your-first-library)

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


## Your First Library

> [!NOTE]
> If you haven't already, give the [Your First Plugin](#your-first-plugin) section a read, as we will build on this knowledge here.

In gdbw, a library plugin is _similar_ to a command plugin in that it requires the `plugin_name_here` table. However, a library does not require `help`, `alias`, or even an entrypoint as it's designed to be called by other plugins (such as commands). These are useful for defining (and grouping) various helper functions you may want to use commonly in plugins e.g. `memory:read`, `memory:readqword`, `memory:readstring` etc.

For this example we will write a small library `memory`, which will contain a few helper function to be used in other plugins.

Like before, create a file `memory.lua` in `plugins/memory.lua`, and insert the following boilerplate:  
```lua
memory = {
    iscommand=false;
}
```

As you can see, this is much simpler than a command due to a library just being a table in global scope, as such they are much more flexible. We can get straight to writing functions!

Here is the full source including a read function:  
```lua
memory = {
    iscommand=false;
}

---Read from target memory. Returns nil on failure
---@param address integer
---@param size integer
---@return string|nil
function memory:read(address, size)
    local success
    local data
    success, data = pcall(function(a, s) return ReadMemory(a, s) end, address, size)
    if success == false then return nil end
    return data
end
```

There are a few things to take note of here, namely the comments before the function, and the `pcall` call. This isn't something gdbw specific but is definitely worth explaining for best practice.

**Type hints**  
The comments with triple-hyphens (`---`) before or during a function are type hints. Somewhat similar to what you'd see in python; they're intended to assist developers and will auto-populate into intellisense pop-ups.

Some examples are below:

<details>

<summary>Type hinting a function</summary>

Imagine you have this function (using python syntax for example):  
```python
def get_register(reg_name: str, ctx: Context64|Context32) -> integer:
    """Returns the value of a register given a context"""
    ...
```

In lua, this would look as follows:  
```lua
---Returns the value of a register given a name and context
---@param reg_name string
---@param ctx Context64|Context32
---@return integer
function get_register(reg_name, ctx) end
```

</details>

<details>

<summary>Type hinting a structure</summary>

Imagine you have this structure (using python syntax for example):  
```python
Symbol = {
    "name": str,
    "address": int,
    "offset": int,
    "modbase": int
}
```

In lua, this would look as follows:  
```lua
---Stores data describing a Symbol
---@class Symbol
---@field name string
---@field address integer
---@field offset integer
---@field modbase integer
```

</details>

For more examples, check out `plugins/shared/Types.lua`, this file contains type hints for gdbw's lua bindings.

**Calling functions that may fail**

The code of interest here is this:  
```lua
success, data = pcall(function(a, s) return ReadMemory(a, s) end, address, size)
if success == false then return nil end
```

When working with functions that may return errors, such as reading memory at a user-provided address, calls should be wrapped in a call to `pcall`. This allows us to check the success of the call, and then handle the error appropriately.

In this case, `success` will be `true` if there were no errors, and only in that case do we return `data`, otherwise we return `nil` to indicate that there was an error during execution.

To use this in another plugin, you can simply call it like so:  
```lua
data = memory:read(address)
if data == nil then
    -- error :(
end
-- do stuff with data
```

That's all there is to it!
