# Rescue_windows
Bring off-screen windows back onto the monitor (Windows 10/11)

---
rescue_windows.py - This is a script to bring off-screen windows application's UI back onto the monitor (Windows 10/11) within visible boundaries

# Usage:
    python rescue_windows.py              # rescue windows that are off-screen / title bar unreachable
    python rescue_windows.py --fit        # also pull in windows that merely hang over an edge
    python rescue_windows.py --dry-run    # just list what would be moved
    python rescue_windows.py --verbose    # print every window considered

# Screenshot:
    <img width="1273" height="292" alt="image" src="https://github.com/user-attachments/assets/2ee2fae1-73ac-45cf-bf25-731ba05bb92c" />

# Notes:
  * No third-party packages needed (pure ctypes).
  * Windows running as Administrator can't be moved unless this script is
    also run as Administrator.
  * Rename to .pyw (or use pythonw.exe) to run silently from a shortcut / hotkey.
---
