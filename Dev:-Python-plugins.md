## Developing plugins in Python

This section relates to integration python plugin functionality in the Memory Process File System - for including the Memory Process File System in stand alone applications and scripts please check out the [Python API](./API:-Python) section.

Python plugin functionality requires that the Memory Process File System is able to access a Python 3.6 installation - either an embedded Python in the python36 sub-directory or on the system path.

Creating a minimal plugin is as simple as dropping a python module called `pym_*` in the plugins directory. Please see the example Python plugin/module _pym_procstruct_ for how to do this.

The Python plugin module should make the `Initialize` and `Close` functions available in its __init__.py file - like in the example below:

**__init__.py**:
```Python
from plugins.pym_testmodule.pym_testmodule import (
    Initialize,
    Close,
)
__all__ = [
    "Initialize",
    "Close",
]
```

**pym_testmodule.py**:
```Python
from vmmpy import *
from vmmpycc import *

def Callback_List(pid, path):
    # not part of example - please see pym_procstruct.py for example info.
    pass

def Callback_Read(pid, path, bytes_length, bytes_offset):
    # not part of example - please see pym_procstruct.py for example info.
    pass

def Callback_Write(pid, path, bytes_data, bytes_offset):
    # not part of example - please see pym_procstruct.py for example info.
    pass

def Initialize(os_target):
    # Check that the operating system is 64-bit Windows. If it's not then raise
    # an exception to terminate loading of this module.
    if os_target != VMMPY_TARGET_WINDOWS_X64:
        raise RuntimeError("Only x64 Windows is supported by the python module.")
    # Register a directory with the VmmPyPlugin plugin manager. The directory
    # is a non-root (i.e. a process) directory and have a custom List function.
    VmmPyPlugin_FileRegisterDirectory(False, 'procstruct', Callback_List)
    # alternatively: register a file (in or not in a sub-directory to /py/) with the
    # python plugin manager. Necessary sub-directories will be created if required.
    VmmPyPlugin_FileRegister(False, 'testdir/testfile.txt', 4096, Callback_Read, Callback_Write)
```
