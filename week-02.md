# Week 2 — Software, Operating Systems, and Files

## Accomplishments

- Built a five-level folder tree, reopened `notes.txt` by its full path, and compared my user folder with the Public folder.
- Watched Notepad and Chrome in Task Manager, and checked my graphics driver in Device Manager.
- Verified the SumatraPDF installer’s digital signature, found its executable, and checked that the app was removed after uninstalling it.
- Matched a Windows update in Update History to a successful Event Viewer entry, then restored and verified a journal file from a ZIP backup.
- Used PowerShell to view Chrome process IDs and base priorities, then repeated the Calculator process lab from memory.

## Reflections

### Following a file path

After watching Crash Course #18 on operating systems and #20 on files and file systems, I drew the folder tree first, then built it in Windows on November 17. When the path I wrote down didn’t work, I corrected it and used it to reopen the file. That gave me a simple way to check my work. The full path had to lead me to the right copy of `notes.txt`. If I get it wrong again, I’ll start at the drive root and check each folder in order.

### Checking what actually changed

After watching Professor Messer’s *Installing Applications* on November 18, I tried the same steps with SumatraPDF. I could see the difference between stopping something that was running and removing something that was installed. After I ended the process, I could still open the app again. After uninstalling, I checked Settings, the install folder, and Task Manager to verify the change.

### Thursday — PowerShell lab

With one Chrome window open, PowerShell showed 12 Chrome processes. Their `BasePriority` values varied. `BasePriority` is the starting scheduling priority for threads created by a process. It helps Windows decide which work gets CPU time when multiple threads are ready to run.

**Command**

```powershell
Get-Process -Name chrome | Select-Object Id, BasePriority
```

**Output**

```text
 Id BasePriority
 5816            8
14924            4
16752            8
18256            8
20184            8
20980            4
26976            8
29108            8
29692            8
31216            4
32348            4
33144           10
```

### Stopping Calculator and checking what changed

I repeated the process lab from memory. With Calculator open, I found it under Task Manager’s **Processes → Apps** and clicked **End task**. The Calculator window closed, and I checked that its entry disappeared from the **Apps** list.

I wondered whether I needed to check **Background processes**, too. If I suspect something is still running, I can check there and confirm the process belongs to the app before ending it. The Calculator program stays on disk, and opening it again starts a new process. The shortcut I want to remember is `Ctrl+Shift+Esc` to open Task Manager.

## Checkpoint

### Backup restore

I backed up my Google Drive journal to a ZIP in Downloads on November 19. I extracted the Week 1 journal into Documents, opened it alongside the Google Drive original, and compared the contents. Both copies opened and the contents matched. I reviewed this result for the Saturday lab on November 21.

### Windows, macOS, and Linux

- **Windows:** Windows has many customization options and works with a wide range of peripherals and apps.
- **macOS:** macOS is an OS written specifically for Apple hardware.
- **Linux:** Linux comes in many distributions, from versions built for specific tasks to general-purpose versions.

### Checkpoint answers

- **Operating system:** The system software that manages files and folders, supports applications and input and output devices, and provides configuration and management tools. **Correction:** It also manages RAM and decides which processes get CPU time.
- **Process:** A program running on a computer. **Correction:** More precisely, it’s a running instance of a program. One app can have multiple processes.
- **File system:** A structured method that an OS uses to organize, name, store, and retrieve data.
- **Device driver:** Software that lets the OS use a piece of hardware. A printer driver helps translate the print job into a format the printer understands.

**Launching Calculator, second attempt**

1. I double-click the app.
2. The OS identifies the app through the Windows shell.
3. Windows starts a process.
4. The loader maps the app’s code and libraries into memory.
5. The CPU executes the app’s startup instructions.
6. The app asks Windows to create a window, and its interface appears on screen.

**Correction from my first attempt:** The CPU decodes machine instructions so the CPU can execute them. Once Calculator is running, Calculator asks Windows to create its window.

## Additional Thoughts

- **Verifying updates and backups**

On November 19, I watched Crash Course #21 on compression and matched Windows Update History for KB5132061 to a successful WindowsUpdateClient event in Event Viewer. I used the same habit when I checked my backup. Opening the restored journal entry and comparing it with the original showed me I could actually get my work back.
