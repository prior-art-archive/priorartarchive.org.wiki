Welcome to the Prior Art Archive github wiki.
* [2019 plans](https://github.com/prior-art-archive/priorartarchive.org/wiki/Plan)
* [Baseline Spec for 2020](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications) w/ updated block diagram
* Estimates of [upkeep](https://github.com/prior-art-archive/priorartarchive.org/wiki/Upkeep)
* [Network](https://github.com/prior-art-archive/priorartarchive.org/wiki/Network)

# Open discussions
* Disentangle versions, unify accounts, clarify and reduce [maintenance costs](Upkeep). 
* Summarize [open crits](Plan) each ~day + sort w/ assigned parties. Reduce cycles to 1d, blocking cycles to 0.5
* Clean up + document the upload/catch/review cycle for [uploading new files](Uploads).

# Notes
## Functional Spec 01/20
The current setup is working for current members and users.   
 
Dan detailed a [Baseline Functional Spec](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications) for refactoring this into something with a core that can be maintained fur under $200/mo, with the website as a more expensive service running on top of it.  

## Meeting 11/19
* Clean up workflow
* Initial update of block diagram (for future plan) -- update further w/ comments
* Review and reduce costs

## Meeting 6/19
**Documentation**: 
* Elastic and cloud configs -- To exchange this week.
* Cisco services and tools still in use:  
* * Kafka users and queues are still live [what visibility do we have into this?]
* * Parser (jar, as lambda trigger): rewriting queries from PTO format to Elastic format 
* Sitemap: includes company name, upload date, source path.  [we could remove extra fields?] 
* Search special characters: cpc schema-field needs to be updated. Searches aren't displaying [likely on parse]
* New PTO request: a) needs a github issue; is a change to the parser.  b) Need to review parser changes on dev.
* New Elastic version (for dev): 6.5.5 + 6.6.1  [can these be unified?]
* _Old Elastic version:  5.6.10_   [elastic still supports 5.6.16, which should be compatible re: the all flag]

**Migration**:
* Parser and other updates ~on June 29.
* Approach this month 1) Update dev, 2) Test it while developing migration scripts 
* Maintain old and new search interfaces [w/ old and new elastics]