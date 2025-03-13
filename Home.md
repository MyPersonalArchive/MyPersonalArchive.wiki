# My Personal Archive
## For all the stuff you want to keep™

A system for creating personal archives self-hosted on on-prem (home), in the cloud (including hybrid) or hosted/commercialized.

Target audience are tech-savvy users.

Key features:
- Users should be able to upload any content from anywhere
- Organizing capabilities
- Automation capabilities
- OCR
- Syncronization or backup capabilities

Future ideas:
- Local LLM processing


## Functionality ideas
- Upload
  - Files
  - Photos
  - PDFs
  - Emails with attachments?
  - All kinds of files? Mime-types?
- Ingest by upload
- Ingest by watching a file directory (Dropbox style)
- Ingest by email
  - Target email address (hard to set up for personal use, easy for "commercial" users
  - Connect to mailbox by POP3 or IMAP to pick up all emails from a folder
  - Convert to PDFs
  - IMAP with optional delete when message is processed, or keep on server
  - POP3?
- OCR locally
- Connect to AI models to categorize and pick out information
- Tags
- "unread" and "reminders"
- Can AI models run locally? Mac etc.

## Technical ideas
- Configurable/Pluggable storage (Can I use from Metamory?)
  - Filesystem
  - Azure Blob storage
  - S3? FTP? Others?
- Configurable naming scheme
  - UUID, numeric, other?
- Configurable folder structure
  - One or more folder levels
  - As in ProFlow: abc/def/ghi, to ensure that not too many files pr. folder
  - Numeric, specify files pr. folder: 1 or 0001 etc.
  - By time, specify format: 2024 or 2024/11 etc.
- Cataloging
  - Metadata file next to file?
  - Database
  - Flat file
- Diferent types of archives
  - Receipts archive
  - Medical, "lønnslipper", "husets mappe"
  - Other archive
- Simple download of all data
- WebDAV access?

.metadata file
- contains relevant info about the stored document
- contains a hash of the stored document

How to ensure document is not tampered?
- Add hash to blockchain? Etherium? Other chains?
- Trusted timestamps?

## APIs

### FileStorage
- Upload (store from stream to disk)
- Download (retrieve from disk to stream)
- List (content on disk)
  - Support for folders and nested folders
- ContentExists and FolderExists

Could include support for uploading and downloading folders as zip or other packaging formats

### Email Ingest
- IMAP/POP3
  - Upload, download and manage content at server
