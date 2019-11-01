The error dialog box is a window with an error icon in the header and body of the message.    
Default window title is "Error". How to change it, you can read [here](https://github.com/vertigra/ExtendedDialogBox/wiki/Editing-dialog-box-title)

In the simple case, it is enough

```C#
new ErrorDialogBox("Test error dialog box").OkButton();
```

This code will display a error dialog box with an OK button and "Test error dialog box" message.