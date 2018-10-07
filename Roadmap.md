Release 1.3.0 (Oct 2018):
- cleanup codebase
  - move ui code to xml
- improve ui
  - remove tick box
  - add "validity" column to every TOTP and only show the countdown when the OTP row has been selected
  - remove global countdown
  - add db path to the initial password dialog
- add keyboard shortcuts
- add settings menu
  - enable/disable showing next otp (off by default)
  - enable/disable notification (off by default)
  - choose whether search should be done by label or issuer (label by default)
- single click show OTPs, copy value to the clipboard and send notification
- double click copy a value to the clipboard and send notification
- add support for 60s tokens
- add support for Steam tokens
- add better search support
  - setting property where user can choose between search by "label" or by "issuer"
- add shortcut window to show all available shortcuts

https://github.com/paolostivanin/OTPClient/projects/2

-------------------------------

Release 1.4.0 (Dec 2018):
- add Authy support (import and export)
- add WinAuth support (import and export)
- add andOTP exports

https://github.com/paolostivanin/OTPClient/projects/3