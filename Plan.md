# Plan of Record

The Archive is a website that archives public prior art: anyone can create an account, upload a file, and have it discoverable on PriorArtArchive.org and indexed by Google Patents.

Currently provided services
* Accounts: a persistent username+password for a combined web + FTP accounts. The web account captures basic profile information, including the public name of your organization.
* FTP upload: an FTP service that you can connect to w/ your account and post files to, for addition to the archive
* File ingestion and indexing: Files added to the archive are tagged (w/ automatically extracted metadata), categorized, and indexed in two places: a PAA-specific elastic search, and Google Patents.  
* Archive search: the landing page at PriorArtArchive is a search field that returns records from the archive.  This was designed to be a standalone search that didn't touch Google servers (since that exposes data about what's being searched by whom), but could in a pinch be a whitelabelled google search of just the Prior Art in Google Patents.


