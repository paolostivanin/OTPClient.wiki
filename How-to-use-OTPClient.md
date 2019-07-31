On the first run, you will be asked:

1. where to store the database file
2. to type two times the encryption password for the database

Please keep in mind that the **password can't be recovered**. This means that if the password is forgotten, **the data is lost**.

After the first run, every time you start the program you will be asked to enter the password you have previously chosen.

### Add a token
There are multiple ways to add a new token to the app:
1. by using the webcam to scan a qrcode, for example, from your smartphone (Scan using webcam)
2. by taking a screenshot of the screen you are currently using (Take screenshot). **This requires gnome-shell**
3. by uploading a qrcode (Select photo). You can, for example, take a screenshot using another tool and then upload the photo using this option.
4. by manually entering the needed info (Manually)

### Delete a token
To delete one or more token just click on the `-` sign next to the `+`. The button will become red and, from now on, every time you click on a row, the row will be deleted.
To exit the deletion mode, just click on the `-` button again.

### Showing a token
To show a token you just need to click (or hit enter or spacebar) on the desired row. This will:
- show the token
- copy the token to the clipboard (**only the default clipboard is supported. External clipboard managers may or may not work**)
- show a notification

Each token is shown by default only 1 time. If you'd prefer to see the current token and the next one, you just need to activate the property "Show next OTP" from the settings menu (top right corner, then click settings)

### Search for a token
By default, a token is searched by its `label`. If you prefer searching by `Issuer`, you can change this property from the top right menu, under settings.
Please note that **it's not possible** to search by label **and** issuer at the same time

### Import and Export
OTPClient supports:
- importing encrypted Authenticator Plus backup
- importing and exporting password encrypted andOTP backup
To import/export a third party file, just open the menu on the top right, select Import or Export and then select the correct provider.