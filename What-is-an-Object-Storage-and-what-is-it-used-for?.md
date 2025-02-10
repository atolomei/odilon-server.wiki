It is common for software applications to have to store a large number of files (such as PDFs, photos, or scanned documents). A common strategy is to use a cloud storage service, but there are cases where these services cannot be used for security, policy, costs ot other reasons. In these cases, there are three strategies and during the life cycle of the application they usually go through each one of them successively.

**The Database**
Most applications use a relational database (MS SQL, PostgreSQL, Oracle, etc.) for their data and the easiest thing for the programmer is to also save the documents in the database in “BLOB” (“binary large object”) type fields.
The problem is that the database grows quickly. Documents take up 10 times more disk space than structured information, there are performance problems and it becomes difficult to manage; simple things like making a backup of the database often take days.

**The File System**
The next step is to use the server's local disk. The application keeps a reference to each document in the database, but stores and accesses them in folders on the server disk. This has limitations: control and security of files stored in the File System, the risk of losing information if a disk fails, and being on guard against disk growth. This strategy is nothing more than creating a rudimentary Object Storage internally; the natural step is to move to one.

**Object Storage**
This is a storage that stores binary objects with associated metadata, is accessed over the network or the Internet, has no file hierarchy like the File System, nor the query power of Relational Databases or NoSQL databases (MongoDB, CouchDB, etc.) but is more efficient and scalable than them for storing files. The three most important services they provide are:

Data redundancy: files are stored redundantly on multiple disks using RAID software or Erasure Codes.

Security: By running on different servers, security management is simplified, they provide disk encryption with modern algorithms, they are integrated with key managers (“Key Management Server”), they have version control and allow configurations such as read-only or write-once-read-many that make deliberate damage difficult.

Scalability: Supports scalability to hundreds or thousands of Terabytes, or even Petabytes in some cases.

Odilon (https://odilon.io) is an Open Source and free Object Storage whose characteristic is simplicity, it does one thing: store files; it is simple to install, manage and integrate into the software applications that use it.