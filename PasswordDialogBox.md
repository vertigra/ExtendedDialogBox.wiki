The password dialog box is a window with a question icon in the header and body of the message and a password input field.        
Default window title is "Enter password". How to change it, you can read [here](https://github.com/vertigra/ExtendedDialogBox/wiki/Editing-dialog-box-title)

In the simple case, it is enough

```C#
string password = null;

PasswordDialogBox dialogBox = new PasswordDialogBox("Enter password");
MessageBoxResult result = dialogBox.OkButton();

if (result == MessageBoxResult.OK)
{
     password = dialogBox.Password;
}
```

This code will display a password dialog box with an OK button and "Enter password" message.     
The entered password will be assigned to the `password` variable after clicking the Ok button