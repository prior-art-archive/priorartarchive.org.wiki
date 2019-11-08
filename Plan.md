# Plan of Record

The Archive is a website that archives public prior art: anyone can create an account, upload a file, and have it discoverable on PriorArtArchive.org and indexed by Google Patents.

## Current plan: PAA site and services (October 2019)
* Accounts: a persistent username+password for a combined web + FTP accounts. The web account captures basic profile information, including the public name of your organization.
* FTP upload: an FTP service that you can connect to w/ your account and post files to, for addition to the archive
* File ingestion and indexing: Files added to the archive are tagged (w/ automatically extracted metadata), categorized, and indexed in two places: a PAA-specific elastic search, and Google Patents.  
* Archive search: the landing page at PriorArtArchive is a search field that returns records from the archive.  This was designed to be a standalone search that didn't touch Google servers (since that exposes data about what's being searched by whom), but could in a pinch be a whitelabelled google search of just the Prior Art in Google Patents.

## Associated services 
* Underlay service: Files are stored on IPFS.  Their upload is timestamped, and metadata is associated with them, in UL messages likewise memorialized on IPFS, and pinned to a [UL] IPFS cluster. (we have not articulated this as a commitment over time, but a Mainline cluster might make this an option in the future)


# Updating the plan + future changes
Changes to the plan of record should update the first section above.  Discussions about future changes will be noted here before being applied.

## Streamlining discussion, November '19
In November we worked through current cloud services & turned off those in only sporadic use. There were discussions about streamlining remaining services in a few ways: 
* Defining a test framework that only requires an independent dev setup for short periods of time
* Separating ingestion from search, and standing up a set of APIs for ingestion that are lightweight to maintain
* Clarifying the upkeep costs of {elastic + FTP + search front-end} which may continue to be >$1k/mo per instance 
* Identifying optional features that can be turned off or replaced as needed to simplify the archiving process.

Separable components might include file ingestion; authentication; sitemap + classification workflow; underlay indexing; elastic indexing + postgres updating; viewing uploaded files + their metadata; simple keywoard searches; uspto query parser for complex + adjacency searches; and an upload interface.

