Summarizing and streamlining maintenance for the Archive.

## Current monthly maintenance costs
### Cloud services
As of November 19, roughly $2.5k 
* Google Cloud Platform:  $150 (stackdriver monitoring+) 
* Heroku: Web + Postgres services.  $?
* Elastic.co: ~$1k/instance. called by Heroku (in v1)
* FTP: ~$500/instance. 
* other AWS: ?

Other services (Elastic + FTP instances) for staging were spun up over the summer, not currently active.

### Client services
As of October 19, roughly 20h  
Responding to email inquiries:  ~5 h   
Analyzing new uploads:  ~15 h across devs + uploaders (resolved w/ better inspectors for all)    
 
### Other: Partner services, administration  
Checking on Google's CPC indexing:  ~1h?  
Updating docs, documenting usage, stats summaries:  ~5h? 
===

## Support  
Current members: roughly 1/2 FTE last year

To explore: AWS credits? 

There is some support for cloud costs, O(10k/y) via [I3](http://iii.pubpub.org). 

## Components  
_from the 2020 [Baseline Spec](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications)_:

Identity / Account API

File upload API

File de-duplication

Metadata extraction

Bulk upload

Web upload interface

Upload status / review interface

Centralized logging

Centralized monitoring / alerts

Upload archival

CPC decoration

Upload indexing (primary)

Search interface (primary)

USPTO query parsing

Upload indexing (third party)