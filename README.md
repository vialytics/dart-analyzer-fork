# dart-analyzer-fork

Patched copies of `analyzer` 12.1.0 and `analysis_server_plugin` 0.3.14 from pub.dev.
They carry two unmerged Dart SDK changes that make analyzer plugins faster under `dart analyze`:

- [CL 574481](https://dart-review.googlesource.com/c/sdk/+/574481): persist the plugin byte store (`analysis_server_plugin`). Ported without `FileByteStore.flush()`, which `analyzer` 12.1.0 does not have.
- [CL 574462](https://dart-review.googlesource.com/c/sdk/+/574462): cache recently resolved libraries (`analyzer`).

Tracking issues: dart-lang/sdk#64202, #63292.

The first commit is the unchanged pub.dev source. Each later commit ports one CL.
After a Flutter upgrade, replace the first commit's packages with the versions the new SDK resolves and port the CLs again.
Delete this repo when both CLs ship in a Flutter stable release.

Use from `analysis_options.yaml`:

```yaml
plugins:
  dependency_overrides:
    analyzer:
      git: {url: git@github.com:vialytics/dart-analyzer-fork.git, path: analyzer, ref: <sha>}
    analysis_server_plugin:
      git: {url: git@github.com:vialytics/dart-analyzer-fork.git, path: analysis_server_plugin, ref: <sha>}
    dart_style: 3.1.8 # the override skips analyzer's version checks; newer dart_style needs a newer analyzer
```
