**Release 5.0.0** (https://github.com/paolostivanin/OTPClient/issues/123):

| Release type | Estimated date | Note | Released |
|:------------:|:--------------:|:----:|:--------:|
| alpha1 | Dec 2025 | - | :x: |
| alpha2 | Jan 2026 | - | :x: |
| beta1 | Feb 2026 | feature freeze | :x: |
| rc | Mar 2026 | - | :x: |
| stable | Apr 2026 | - | :x: |


To-Do list:
- [ ] create new UI compatible with GTK5 (replace GtkTreeView, GtkDialog, etc)
  - [ ] use a technology that will allow OTPClient to work on smaller screen (e.g. libadwaita) ([#262](https://github.com/paolostivanin/OTPClient/issues/262))
  - [ ] columns must be resizable
  - [ ] rows must be reordable
- [ ] implement all current features
  - [ ] drop andOTP support since that it's no longer maintained
  - [ ] add new providers ([#322](https://github.com/paolostivanin/OTPClient/issues/322))
- [ ] add full search support ([#267](https://github.com/paolostivanin/OTPClient/issues/267))
- [ ] seamless support for multiple DBs (e.g. left column dbs, rigth column content)
  - [ ] add option to export DBs one by one
  - [ ] add option to export DBs into a single file
- [ ] extensive testing