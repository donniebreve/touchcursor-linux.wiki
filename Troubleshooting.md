# 1. Check the service status
``` console
systemctl --user status 'touchcursor*' -all
```

# 2. Check the journal logs
``` console
journalctl --user-unit touchcursor --since -10m
```

``` console
(in console 1): journalctl --user-unit touchcursor --follow
(in console 2): systemctl --user restart touchcursor
```

# 3. Try debugging
Go to the project folder
``` console
cd ~/{downloaded path}
```

Debug:
``` console
make debug
```
