# Re-install iOS pods and Android libs

In some scenario, you'll face some issues with Pods and Android libs, executing this command might solve some of them.

```bash
npx expo prebuild --clean
```

Beware that this will erase the `android` and `ios` folder, make sur to commit any valuable changes to those directory before executing the command to be able to get them back.