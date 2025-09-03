# Guide: Remote Debugging (User Mode)

> [!WARNING]
> This feature is in early stages. Expect bugs - if you run into any please raise an issue!

gdbw currently supports remote debugging over an unauthenticated TCP connection.

## Debuggee Setup

1. Install Windows SDK (See top of [Guide: Installing gdbw](https://github.com/iilegacyyii/gdbw/wiki/Guide:-Installing-gdbw))
2. As an administrator, run `dbgsrv.exe -t tcp:port=9001` replacing `9001` with a port number of your choice.

## Host Setup

If you haven't already, you require these steps from the gdbw install guide:  
1. Install Windows SDK (See top of [Guide: Installing gdbw](https://github.com/iilegacyyii/gdbw/wiki/Guide:-Installing-gdbw))
2. Run `install.ps1`, this copies required DLLs from the windows SDK into your gdbw installation directory.

Then you can run gdbw as normal, specifying the debuggee host and port in `--remote` (`-r`), for example:  
```
gdbw -c notepad.exe --remote 172.30.32.207:9001
```

That's all! Again, if you run into bugs or have feedback to give please do raise an issue on our repo.

<img width="1042" height="873" alt="image" src="https://github.com/user-attachments/assets/2dc666bc-fc6e-4149-b5f4-b8b5c4b27153" />
