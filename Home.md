Welcome to the Windows10_LTSC wiki!

To restore the old volume mixer:
Start > RegEdit > HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion
Create a new key under current version called MTCUVC and then create a new DWORD value inside of MTCUVC called EnableMtcUvc. Leave it with a value of 0.

Start menu shortcuts
C:\Users\$User%\
```
\AppData\Roaming\Microsoft\Windows\Start Menu\Programs
```

Navigation page:

## CMD commands
As commented on [StackOverflow](https://stackoverflow.com/questions/8055371/how-do-i-run-two-commands-in-one-line-in-windows-cmd)
<p>
Source: Microsoft, Windows XP Professional Product Documentation:

[Command shell overview](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-xp/bb490954(v=technet.10))

[An A-Z Index of Windows CMD commands](https://ss64.com/nt/syntax-conditional.html)

<p>
Using multiple commands and conditional processing symbols

You can run multiple commands from a single command line or script using conditional processing symbols. When you run multiple commands with conditional processing symbols, the commands to the right of the conditional processing symbol act based upon the results of the command to the left of the conditional processing symbol.

    For example, you might want to run a command only if the previous command fails. Or, you might want to run a command only if the previous command is successful.

    You can use the special characters listed in the following table to pass multiple commands.

        & [...]
        command1 & command2
        Use to separate multiple commands on one command line. Cmd.exe runs the first command, and then the second command.

        && [...]
        command1 && command2
        Use to run the command following && only if the command preceding the symbol is successful. Cmd.exe runs the first command, and then runs the second command only if the first command completed successfully.

        || [...]
        command1 || command2
        Use to run the command following || only if the command preceding || fails. Cmd.exe runs the first command, and then runs the second command only if the first command did not complete successfully (receives an error code greater than zero).

        ( ) [...]
        (command1 & command2)
        Use to group or nest multiple commands.

        ; or ,
        command1 parameter1;parameter2
        Use to separate command parameters.

## Services
Get the service configuration by running the following command in <strong>PowerShell</strong>:

```
get-service
```



A detailed description for the services command