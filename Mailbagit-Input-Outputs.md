## Account-level files (mbox, pst)

**Command**

mailbagit path/to/account.mbox -i mbox -d eml pdf

**Input**

path/to/account.mbox
path/to/otherFile.docx

**Output**

path/to/account/bagit.txt
path/to/account/bagit.txt
path/to/account/mailbag.csv
...
path/to/account/data/mbox/account.mbox
path/to/account/data/eml/Inbox/message1.eml
path/to/account/data/eml/Inbox/message2.eml
path/to/account/data/pdf/Inbox/message1.pdf
path/to/account/data/eml/Inbox/message2.eml
path/to/otherFile.docx

_ignores all files without .mbox extension (not case sensitive)_

## Message-level files (eml, msg)

**Command**

mailbagit path/to/parent/directory/Inbox -i eml -d pdf

**Input**

path/to/parentDirectory/Inbox/message1.eml
path/to/parentDirectory/Inbox/message2.eml
path/to/parentDirectory/Inbox/Listservs/message1.eml
path/to/parentDirectory/Inbox/Listservs/message2.eml
path/to/parentDirectory/Inbox/Listservs/Code4Lib/message1.eml
path/to/parentDirectory/Inbox/Listservs/Code4Lib/message2.eml
path/to/parentDirectory/otherFile.docx

**Output**

parentDirectory/bagit.txt
parentDirectory/mailbag.csv
...
parentDirectory/data/eml/Inbox/message1.eml
parentDirectory/data/eml/Inbox/message2.eml
parentDirectory/data/eml/Inbox/Listservs/message1.eml
parentDirectory/data/eml/Inbox/Listservs/message2.eml
parentDirectory/data/eml/Inbox/Listservs/Code4Lib/message1.eml
parentDirectory/data/eml/Inbox/Listservs/Code4Lib/message2.eml
parentDirectory/data/pdf/Inbox/message1.pdf
parentDirectory/data/pdf/Inbox/message2.pdf
parentDirectory/data/pdf/Inbox/Listservs/message1.pdf
parentDirectory/data/pdf/Inbox/Listservs/message2.pdf
parentDirectory/data/pdf/Inbox/Listservs/Code4Lib/message1.pdf
parentDirectory/data/pdf/Inbox/Listservs/Code4Lib/message2.pdf

## imap

**input directory arg**
path/to/output

**Output**
