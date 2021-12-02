## Account-level files (pst)

**Command**

`mailbagit path/to/account.pst --mailbag-name allfacstaff -i pst -d eml pdf`

**Input**

```
path/to/account.pst
path/to/otherFile.docx
```

_ignores all files without .pst extension (not case sensitive)_

**Output**

```
path/to/allfacstaff/bagit.txt
path/to/allfacstaff/bagit.txt
path/to/allfacstaff/mailbag.csv
...
path/to/allfacstaff/data/pst/account.mbox
path/to/allfacstaff/data/eml/Inbox/message1.eml
path/to/allfacstaff/data/eml/Inbox/message2.eml
path/to/allfacstaff/data/eml/Trash/message1.eml
path/to/allfacstaff/data/eml/Trash/message2.eml
path/to/allfacstaff/data/pdf/Inbox/message1.pdf
path/to/allfacstaff/data/pdf/Inbox/message2.pdf
path/to/allfacstaff/data/pdf/Trash/message1.pdf
path/to/allfacstaff/data/pdf/Trash/message2.pdf
path/to/otherFile.docx
```

## Folder-level files (mbox)

**Command**

`mailbagit path/to/account --mailbag-name allfacstaff -i mbox -d eml pdf`

**Input**

```
path/to/account/Inbox.mbox
path/to/account/Trash.mbox
path/to/account/otherFile.docx
```

_ignores all files without .mbox extension (not case sensitive)_

**Output**

```
path/to/account/allfacstaff/bagit.txt
path/to/account/allfacstaff/bagit.txt
path/to/account/allfacstaff/mailbag.csv
...
path/to/account/allfacstaff/data/mbox/Inbox.mbox
path/to/account/allfacstaff/data/mbox/Trash.mbox
path/to/account/allfacstaff/data/eml/Inbox/message1.eml
path/to/account/allfacstaff/data/eml/Inbox/message2.eml
path/to/account/allfacstaff/data/eml/Trash/message1.eml
path/to/account/allfacstaff/data/eml/Trash/message2.eml
path/to/account/allfacstaff/data/pdf/Inbox/message1.pdf
path/to/account/allfacstaff/data/pdf/Inbox/message2.pdf
path/to/account/allfacstaff/data/pdf/Trash/message1.pdf
path/to/account/allfacstaff/data/pdf/Trash/message2.pdf
path/to/account/otherFile.docx
```

## Message-level files (eml, msg)

**Command**

`mailbagit path/to/parentDirectory -m allfacstaff -i eml -d pdf`

**Input**

```
path/to/parentDirectory/Inbox/message1.eml
path/to/parentDirectory/Inbox/message2.eml
path/to/parentDirectory/Inbox/Listservs/message1.eml
path/to/parentDirectory/Inbox/Listservs/message2.eml
path/to/parentDirectory/Inbox/Listservs/Code4Lib/message1.eml
path/to/parentDirectory/Inbox/Listservs/Code4Lib/message2.eml
path/to/parentDirectory/Trash/spam.eml
path/to/parentDirectory/otherFile.docx
```

_ignores all files without .eml extension (not case sensitive) and directories that do not contain .eml files_

**Output**

```
parentDirectory/allfacstaff/bagit.txt
parentDirectory/allfacstaff/mailbag.csv
...
parentDirectory/allfacstaff/data/eml/Inbox/message1.eml
parentDirectory/allfacstaff/data/eml/Inbox/message2.eml
parentDirectory/allfacstaff/data/eml/Inbox/Listservs/message1.eml
parentDirectory/allfacstaff/data/eml/Inbox/Listservs/message2.eml
parentDirectory/allfacstaff/data/eml/Inbox/Listservs/Code4Lib/message1.eml
parentDirectory/allfacstaff/data/eml/Inbox/Listservs/Code4Lib/message2.eml
parentDirectory/allfacstaff/data/eml/Trash/spam.eml
parentDirectory/allfacstaff/data/pdf/Inbox/message1.pdf
parentDirectory/allfacstaff/data/pdf/Inbox/message2.pdf
parentDirectory/allfacstaff/data/pdf/Inbox/Listservs/message1.pdf
parentDirectory/allfacstaff/data/pdf/Inbox/Listservs/message2.pdf
parentDirectory/allfacstaff/data/pdf/Inbox/Listservs/Code4Lib/message1.pdf
parentDirectory/allfacstaff/data/pdf/Inbox/Listservs/Code4Lib/message2.pdf
parentDirectory/allfacstaff/data/pdf/Trash/spam.eml
```

**Problem: What to do if a directory contains both .eml and other files?**

```
    path/to/parentDirectory/Inbox/message1.eml
    path/to/parentDirectory/Inbox/message2.eml
--> path/to/parentDirectory/Inbox/otherFile.docx
    path/to/parentDirectory/Inbox/Listservs/message1.eml
    path/to/parentDirectory/Inbox/Listservs/message2.eml
    path/to/parentDirectory/Inbox/Listservs/Code4Lib/message1.eml
    path/to/parentDirectory/Inbox/Listservs/Code4Lib/message2.eml
    path/to/parentDirectory/Trash/spam.eml
```

## IMAP

**Command**

`mailbagit path/to/output -m allfacstaff -i imap -d mbox pdf -- imap_host imap.gmail.com --imap_user sample@gmail.com --imap_password password`

**Output**

```
path/to/output/allfacstaff/bagit.txt
path/to/output/allfacstaff/mailbag.csv
...
path/to/output/allfacstaff/data/mbox/allfacstaff.mbox
path/to/output/allfacstaff/data/pdf/Inbox/message1.pdf
path/to/output/allfacstaff/data/pdf/Inbox/message2.pdf
path/to/output/allfacstaff/data/pdf/Inbox/Listservs/message1.pdf
path/to/output/allfacstaff/data/pdf/Inbox/Listservs/message2.pdf
path/to/output/allfacstaff/data/pdf/Inbox/Listservs/Code4Lib/message1.pdf
path/to/output/allfacstaff/data/pdf/Inbox/Listservs/Code4Lib/message2.pdf
```
