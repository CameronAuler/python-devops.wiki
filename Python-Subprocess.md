## subprocess.run()
The `subprocess.run()` function passes a system command to the system. The required keyword arguments include `shell` which determines if the command is passed through the command shell(*CMD*) or not. The code for running a basic command is shown below.

### put.py Code:
```
import subprocess

subprocess.run("echo Hello", shell=True)
```
### Output:
```
PS C:\Users\CM8817\Github\CSDEV.py\Code\Subprocesses> python sub.py
Hello
```


## Resources
- [Python 3 Subprocess Module - Run terminal commands from a Python program.](https://www.youtube.com/watch?v=yOBBq3dl0to)