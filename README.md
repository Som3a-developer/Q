<p align="center"><img src="assets/header.svg" alt="Q" width="100%"></p>


C# console client. It connects to a TCP server on `127.0.0.1:9080`, identifies itself (seat ID, Arabic name, department, section) and then handles the server's commands: it receives an image, creates a file, compresses it into a ZIP, receives a binary object and an XML object (`FileMetaData`: file name, size, extension) and uploads a file back.

The client source is in `Program.cs`. A matching server is not part of this repo.
