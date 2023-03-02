## The `misc/web` directory

The directory _misc/web_ exists as a sub-directory to the file system root.

The directory contain web browser related information such as browser history from supported web browsers.

The files in the **misc/web** directory are listed in the table below:
| File                  | Description                                                             |
| --------------------- | ----------------------------------------------------------------------- |
| readme.txt            | General information about the web module.                               |
| web.txt               | Web browser history.                                                    |

Files in the _misc/web_ directory are read-only.


### Supported web browsers:

| Supported Browser     |
| --------------------- |
| Google Chrome         |
| Microsoft Edge (new)  |
| Firefox               |

### Example

The example shows the _misc/web_ directory with the files _readme.txt_ and _web.txt_. The _web.txt_ contains web browser information.

[[resources/root_misc_web.png]]


### For Developers
The _misc/web_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _modules/m_misc_web.c_ in the _vmm_ project.

