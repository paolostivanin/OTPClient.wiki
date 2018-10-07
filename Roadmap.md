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
- add support for custom periods (10 - 120 seconds inclusive)
- add support for custom digits (4 - 10 digits inclusive)
- add support for Steam tokens
- add shortcut window that shows all available shortcuts

https://github.com/paolostivanin/OTPClient/projects/2

-------------------------------

Release 1.4.0 (Dec 2018):
- add Authy support (import and export)
- add WinAuth support (import and export)
- add andOTP exports

https://github.com/paolostivanin/OTPClient/projects/3