pws is the heart and soul of the pwt suite. It handles encryption of your entire password storage. But first we need to discuss what exactly the password storage is.

## Breakdown
There's 3 layers involved in storing your passwords. Starting from the bottom, you have

1. **The Encrypted Password Storage**

    This is the folder that holds all of your password libraries in an encrypted form. By default this is located at `~/.epws`.

2. **The Decrypted Password Storage**.

    This is the folder that holds all of your password libraries in a decrypted, editable state. If you are storing your library on your computer, this is location at `~/.pws/` by default. You will first need to decrypt your password storage in order to edit any of the files at this location. It is **highly advisable** to never manually edit the files in this folder. I encourage you to edit your password libraries using the tools bundled in pwt instead. Editing manually may result in data corruption or unreadable libraries.

3. **The Password Libraries**

    The password libraries are the individual csv files that you save your passwords to. They are located inside your password storage and get automatically encrypted with the password storage.

    The schema of the library csv files are:

        Description,Address,Username,Password

    All of the columns are stored in plain text except for the Password column. The password is encrypted with AES-256 encryption using a personally generated [password key](Password-Keys) on your local computer. The passwords will only ever be viewable by those who share the same password key.


## Reference
     usage : pws [option] <encrypted_pws|default ~/.epws> <decrypted_pws|default ~/.pws>
    Options:
        -e : encrypt the decrypted storage
        -d : decrypt the encrypted storage
        -i : initialize a new encrypted storage