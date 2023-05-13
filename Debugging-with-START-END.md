## Debugging

To aid in debugging there are two special comments that can be used `--START--` and `--END--`.

```
ui.console("This will not happen.")
--START--
ui.console("Debug here!")
--END--
ui.console("This will not happen either.")
```

This is useful if you are working on a relatively big script and want to test-run only a small part of it.


If you "by mistake" add the END before START it will be ignored.