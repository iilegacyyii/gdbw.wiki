# Commands Reference

This document details all commands that ship with gdbw out of the box.

## breakpoint
Add and enable a software breakpoint at a given address

**alias**
```text
breakpoint, bp
```

**usage**
```bash
breakpoint <address>
```

**examples**
```bash
breakpoint 0x401000
breakpoint main
breakpoint ntdll!ZwTerminateProcess
bp rip+0x20
```

## breakpointenable
Enable a breakpoint given a breakpoint id

**alias**
```text
breakpointenable, enable
```

**usage**
```bash
breakpointenable <id>
```

**examples**
```text
breakpointenable 1
enable 4
```
## breakpointdisable
Disable a breakpoint given a breakpoint id

**alias**
```text
breakpointdisable
```

**usage**
```bash
breakpointdisable <id>
```
## clear
Clear the terminal

**alias**
```text
clear
```

**usage**
```bash
clear
```

**examples**
```
clear
```
## continue
Continue debuggee execution

**alias**
```text
continue, c
```

**usage**
```text
continue
```

**examples**
```text
continue
c
```
## delbreakpoint
Delete a breakpoint given a breakpoint id

**alias**
```text
delbreakpoint, delbp, del
```

**usage**
```text
delbreakpoint <id>
```

**examples**
```text
delbreakpoint 1
delbp 4
del 0
```
## disassemble
Disassemble a function or region of memory starting at address. `address` defaults to the instruction pointer.

**alias**
```text
disassemble, disas
```

**usage**
```bash
disassemble [address]
```

**examples**
```text
disassemble
disas
disassemble main
disas rip+0x40
```
## examine
Examine data in memory at a given address. 

- `count` defaults to 1, 
- `format` defaults to pointer-size (aka `qword`/`dword`).
  - can be one of `word`/`dword`/`qword`/`cstring` (wide character strings not yet supported, output will look strange)

**alias**
```text
examine, x
```

**usage**
```text
examine [address] [-c count] [-f format]
```

**examples**
```text
examine $peb
x rsp+0x20 --count 10
x ntdll --format cstring
x 0x7ffe0000 -f qword -c 16
```
## help
Displays help for all or a given command.

**alias**
```text
help
```

**usage**
```text
help [command]
```

**examples**
```
help
help stepinto
help si
```
## info
Display information about the current state.

**alias**
```text
info
```

**usage**
```text
info [breakpoint|bp|registername]
```

**examples**
```text
info
info bp
info breakpoint
info rax
```
## prompt
Command responsible for running the gdbw prompt

> [!WARNING]
> This command is not indended to be executed by the user. If you do, expect the unexpected.

**alias**
```text
prompt
```

**usage**
```bash
prompt
```

## search
Search for a pattern of bytes given a `search base` and `pattern`.

**alias**
```text
search, locate
```

**usage**
```text
search <searchbase> <pattern>
```

**examples**
```text
search cmd.exe MZ
locate 0xf840020000 AAABBBCCC
```

## stepinto
Step into the next instruction.

**alias**
```text
stepinto, si
```

**usage**
```text
stepinto
```

**examples**
```text
stepinto
si
```

## stepover
Step over the next instruction.

**alias**
```text
stepover, so, ni
```

**usage**
```text
stepover
```

**examples**
```
stepover
so
ni
```

## vmmap
Display and search virtual memory pages.

**alias**
```text
vmmap
```

**usage**
```text
vmmap [address]
```

**examples**
```text
vmmap
vmmap $peb
vmmap ntdll
```