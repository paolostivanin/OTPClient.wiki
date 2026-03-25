**Release 5.0.0** (https://github.com/paolostivanin/OTPClient/issues/123):

| Release type | Estimated date | Note | Released |
|:------------:|:--------------:|:----:|:--------:|
| alpha1 | 17/Mar/2026 | - | :white_check_mark: |
| alpha2 | 02/Apr/2026 | - | :x: |
| alpha3 | May 2026 | - | :x: |
| beta1 | Jun 2026 | feature freeze | :x: |
| rc | Aug/Sep 2026 | - | :x: |
| stable | Sep/Oct 2026 | - | :x: |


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