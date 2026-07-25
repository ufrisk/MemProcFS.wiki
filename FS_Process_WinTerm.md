## The `winterm` per-process directory

The directory _winterm_ exists as a sub-directory in each **WindowsTerminal.exe** process directory in an x64 Windows 11 memory capture.

The Windows Terminal module recovers the text retained in the active screen and scrollback buffer of each detected terminal. Multiple terminal buffers, such as buffers belonging to different tabs or panes, are exposed separately and are also combined into a single text file. The separate _console_ module handles traditional **conhost.exe** console windows.

The files in the **winterm** directory are listed in the table below:
| File                           | Description                                                                 |
| ------------------------------ | --------------------------------------------------------------------------- |
| terminal.txt                   | Recovered text from all detected terminal buffers, with numbered headings when more than one buffer is present. |
| terminal-NNN.txt               | Recovered text from one detected terminal buffer.                           |
| terminals.txt                  | Buffer index containing virtual addresses, dimensions, cursor positions, recovered byte counts and heuristic command counts. |
| commands-heuristic.txt         | Candidate commands extracted from recognizable PowerShell and cmd.exe prompts. |

Facts in short:
 - Supports Windows 11. Windows 10 is not supported.
 - Supports Windows Terminal on x64 Windows when _info.db_ contains a matching layout.
 - The directory may be empty if the layout or terminal buffers cannot be validated against the captured memory.
 - Only text still retained in the active screen and scrollback buffers is recovered. This is not persisted command history.
 - Paged-out, cleared or overwritten memory may result in incomplete or missing text.
 - Each recovered buffer is exposed as _terminal-NNN.txt_; _terminal.txt_ combines all recovered buffers.
 - _commands-heuristic.txt_ is heuristic data. It may be empty, miss commands or contain false positives and should not be treated as authoritative command history.

Files in the _winterm_ directory are read-only.



### Example

The example below shows _terminal.txt_ recovered from a Windows 11 memory capture. The file is selected in Explorer and its recovered PowerShell screen and scrollback text is shown in the preview pane.

[[resources/proc_winterm.png]]



### For Developers
The _winterm_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _modules/m_proc_winterm.c_ in the _vmm_ project. Version-specific Windows Terminal layouts are loaded from the _wt_ module in _info.db_ and are validated against the captured memory before text is exposed.
