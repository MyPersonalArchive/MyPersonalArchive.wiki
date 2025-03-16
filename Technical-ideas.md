
# Technical ideas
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
