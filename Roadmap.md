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
- [ ] implement the following features
  - [ ] Load QR from webcam or file (drop clipboard)
  - [ ] Add manually (same as now)
  - [ ] Import from 3rd party (same as now)
  - [ ] Export (same as now)
  - [ ] Database mgmt (same as now)
  - [ ] Settings (same as now)
  - [ ] Keyboard shortcuts
  - [ ] Right click menu on row
  - [ ] Full search support ([#267](https://github.com/paolostivanin/OTPClient/issues/267))
- [ ] seamless support for multiple DBs (e.g. left column dbs, rigth column content)
  - [ ] add per-DB import/export
- [ ] extensive testing