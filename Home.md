**Overview:**

The intent of the project is to find the broken links from a webpage. As part of frequent releases over a week, this has been a constant challenge to maintain the sanity of the overall we project. Currently to time bound the overall runtime, the total no of hits is set to 1000. But this is configurable from the global variable MAX.

**The Code works in two steps:**
1. Step 1 - The Crawler identifies the list of unique URL's from the starting endpoint mentioned. Currently the url is hard coded.And can be changed accordingly.
2. Step 2 - The FindBrokenLink identifies the set of unique URL's where the HTTP Response Code is not 200 or the message is not OK.

**Expected Output:**
1. Log file for all the links as part of Crawler.
2. Log File for the Broken URL's.
3. Log file as part of App log to check the HTTP status and response message for all the URL's.

**External Dependency:**
commons-validator-1.6 => Being used to validate the URL's.

This is the first version of the product and will try to improvise it further.

P.S. Thanks to the google and the resources being referred. :)


