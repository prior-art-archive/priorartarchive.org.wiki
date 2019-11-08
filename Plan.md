# Plan of Record

The Archive is a website that archives public prior art: anyone can create an account, upload a file, and have it discoverable on PriorArtArchive.org and indexed by Google Patents.

## Currently plan: PAA site and services (October 2019)
* Accounts: a persistent username+password for a combined web + FTP accounts. The web account captures basic profile information, including the public name of your organization.
* FTP upload: an FTP service that you can connect to w/ your account and post files to, for addition to the archive
* File ingestion and indexing: Files added to the archive are tagged (w/ automatically extracted metadata), categorized, and indexed in two places: a PAA-specific elastic search, and Google Patents.  
* Archive search: the landing page at PriorArtArchive is a search field that returns records from the archive.  This was designed to be a standalone search that didn't touch Google servers (since that exposes data about what's being searched by whom), but could in a pinch be a whitelabelled google search of just the Prior Art in Google Patents.

## Associated services 
* Underlay service: Files are stored on IPFS.  Their upload is timestamped, and metadata is associated with them, in UL messages likewise memorialized on IPFS, and pinned to a [UL] IPFS cluster. (we have not articulated this as a commitment over time, but a Mainline cluster might make this an option in the future)
* 

# Updating the plan + future changes
Any changes to the plan of record will update the first section above.

In November '19 there have been discussions about separating ingestion from search, and standing up a set of APIs that are lightweight to maintain, independent of {elastic + search front-end} which may continue to cost >$1k/mo per instance + developent maintenance.  

Components might include file ingestion; authentication; sitemap + classification workflow; underlay indexing; elastic indexing + postgres updating; viewing uploaded files + their metadata; simple keywoard searches; uspto query parser for complex + adjacency searches; and an upload interface.

