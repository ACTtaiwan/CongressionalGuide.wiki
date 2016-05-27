_Note that this information is notes for development and may or may not be used in the final code._

### Info Source
* For elected members of Congress (currently in office) we can derive all their information from <http://sunlightfoundation.com/api/>. This includes what bills they supported so thus yes, if they supported Taiwan related legislation.
* Candidate Lookup <http://sunlightlabs.github.io/realtime-docs/#candidates>
* Candidate Detail (find website/facebook/twitter links)
	* Ballotpedia: <https://ballotpedia.org> - Candidates are /[name] i.e. https://ballotpedia.org/Ron_Crumpton
	* What we used in V1: <http://www.politics1.com/>
* ~~Candidate and Elected information with an API: <http://votesmart.org/share/api>~~ *looks like this does not provide any social media info*

#### Flow
Original [here](images/Congression-backend-flow.graphml) (use yEd)
[[images/Congression_backend_flow.png]]

### Web Scrapers
We will likely again have to scrape webpages again to get the info we need. Below are open source web scrapers.
* https://github.com/scrapinghub
* http://scrapy.org