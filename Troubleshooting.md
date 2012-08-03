## Problem: WSOD (White screen of death)
### Solution:
Make sure your php.ini file has
```yaml
memory_limit = 128M ; or higher
```
...and then restart your server!