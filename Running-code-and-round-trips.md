### Running code using the Value Flows vocabularies

Round trip means that one app publishes some Value Flows Linked Open Data and a different app consumes it.

*Note: we mostly don't do the usual UI-first, we do ugly-first. Get something up and running. Make it work.*

* [Holodex](https://github.com/open-app/holodex) *(this one was done UI-first; it's the only beautiful one; we're not sure why they are hanging out with the rest of us...)*
* Linked Data Browser (LDB): [code](https://github.com/valueflows/linked-data-browser), [demo](http://valueflows.github.io/linked-data-browser/).
* [NRP LOD agents](http://nrp.webfactional.com/api/agent-jsonld/) round trips to [Valdev LOD agent query](http://valdev.webfactional.com/api/agent-jsonld-query/) and [to LDB](http://valueflows.github.io/linked-data-browser/?viewId=nodeList&focusId=http%3A%2F%2Fnrp.webfactional.com%2Fapi%2Fagent-jsonld%2F)
* Personator: [code](https://github.com/holodex/personator), [demo](https://personator.herokuapp.com) - can round trip [to LDB if run thru rawgit to add CORS headers](http://valueflows.github.io/linked-data-browser/?viewId=nodeList&focusId=https%3A%2F%2Frawgit.com%2Fbhaugen%2Fopen-data-self%2Fmaster%2Fdata.json). See images below.

Let's do more, gang!

##_Personator app..._
***
![personator_start](https://cloud.githubusercontent.com/assets/117439/11744074/ada803e8-9fd2-11e5-93ed-1e5d0c20fd2b.png)
***
## _...round trips to Linked Data Browser:_
***
![personator_round_trip](https://cloud.githubusercontent.com/assets/117439/11743982/b0a90df4-9fd1-11e5-9e70-9b76b0d78469.png)
***
