# Ideas and Enhancements

- Check `_()`, `N_()`, `n_()` and `Nn_()` parameters - only Strings without interpolation (replace `rake check:pot`)
- Check `_()` parameter - run spell checker
- Do not use log variable (conflicts with `log.info "..."` and others)
- Do not use `Yast::String` module (use the native ruby `String`)
- Do not use the `Yast::URL` module (use native Ruby `URI`)
- Do not use `deep_copy()`
- Do not use `Yast::Integer` module (use native Ruby)
- Do not use a string literal as a `PushButton` argument, make sure `_()` or `Label.OKButton` etc. is used (see https://github.com/yast/yast-autoinstallation/pull/150/files)
