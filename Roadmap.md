Release 3.0.0 (**tentative**: May 2021)
- https://github.com/paolostivanin/OTPClient/projects/5

This release will be GTK>=4.0 only. I will drop support for the older toolkit and older deps (this simplifies development, sorry).

Therefore, the new minimum requirements will be:

|Name|Min Version|
|----|-----------|
|GTK+|4.0|
|Glib|2.58|
|jansson|2.10.0|
|libgcrypt|1.8.0|
|libzip|1.5.0|
|libpng|1.2.0|
|[libcotp](https://github.com/paolostivanin/libcotp)|1.2.1|
|zbar|0.20|

Should your system not be compatible with those requirements, please switch to the flatpak version (or upgrade your OS :))