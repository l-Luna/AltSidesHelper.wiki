To enable verbose logging, open modsettings-Everest.celeste in your saves folder, and replace the line beginning with `LogLevels` with:

```yaml
LogLevels:
  '': Info
  AltSidesHelper: Verbose
```
This causes most customizations to be logged. You probably don't want this, unless you're a mod author investigating an incompatibility, or you're sending me a bug report. It fills your `log.txt` pretty quickly.