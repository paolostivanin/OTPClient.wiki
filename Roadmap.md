**Release 5.0.0** (https://github.com/paolostivanin/OTPClient/issues/123):

| Release type | Estimated date | Note | Released |
|:------------:|:--------------:|:----:|:--------:|
| alpha1 | Mar 2026 | - | :heavy_check_mark: : |
| alpha2 | June 2026 | - | :x: |
| beta1 | Sep 2026 | feature freeze | :x: |
| rc | Nov 2026 | - | :x: |
| stable | Dec-2026 | - | :x: |


To-Do list:
- [x] create new UI compatible with GTK5 (replace GtkTreeView, GtkDialog, etc)
  - [x] use a technology that will allow OTPClient to work on smaller screen (e.g. libadwaita) ([#262](https://github.com/paolostivanin/OTPClient/issues/262))
  - [x] columns must be resizable
  - [x] rows must be reordable
- [x] implement the following features
  - [x] Load QR from webcam or file (drop clipboard)
  - [x] Add manually (same as now)
  - [x] Import from 3rd party (same as now)
  - [x] Export (same as now)
  - [x] Database mgmt (same as now)
  - [x] Settings (same as now)
  - [x] Keyboard shortcuts
  - [x] Right click menu on row
  - [x] Full search support ([#267](https://github.com/paolostivanin/OTPClient/issues/267))
- [x] seamless support for multiple DBs (e.g. left column dbs, rigth column content)
  - [x] add per-DB import/export
  - [x] add moving items between dbs
- [ ] extensive testing