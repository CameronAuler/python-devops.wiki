- [Python 3 Subprocess Module - Run terminal commands from a Python program.](https://www.youtube.com/watch?v=yOBBq3dl0to)

## subprocess.run()
The `subprocess.run()` function passes a system command to the system. Keyword arguments include `shell` which determines if the command is passed through a shell or not. an example of this command is as follows . . .

```
import subprocess

subprocess.run("echo Hello", shell=True)
```

```
PS C:\Users\CM8817\Github\CSDEV.py\Code> python sub.py
Hello
```