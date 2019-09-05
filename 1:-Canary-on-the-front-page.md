Problem: we want to deploy a front end, but we are worried that if we break something we will have a flood of support calls (millions of users, y'see?). So we'll restrict the new page to just 10% of requests and then we can monitor support calls. 

We'll just make the header red to demonstrate this.

We need a:

* VirtualService
* DestinationRule
* IngressGateway (this will need to be done in advance I think?)

