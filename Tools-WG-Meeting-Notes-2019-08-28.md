August 28, 11:00am EDT via conference call

**Attendees**

* Brian Wood, Samsung
* Mark Kasulaitis, Corsec
* Maureen Barry, Oracle
* David Martin, NCSC

**Notes**

The call started with a review of the [Documents & Templates Needed](https://github.com/itc-wgtools/cPP-Tools/wiki/Documents-&-Templates-Needed) page. Brian stated that everything marked off had at least been created even if it hadn't been approved yet. He noted that he is working on the maintenance document now, but that the IT pieces are likely to slide to the Phase 3 after the ICCC due to timing.

The call then moved on to a review of the open Pull Requests starting with [#27](https://github.com/itc-wgtools/cPP-Tools/pull/27). This is the one remaining issue for the Phase 1 documents that has not been approved yet. David said he would review this and approve it (or suggest a change) based on the update Brian had posted.

There was a quick review of [#42](https://github.com/itc-wgtools/cPP-Tools/pull/42) though no one on the call had reviewed the tool yet.

Brian then showed the example for the github.io homepage [#44](https://github.com/itc-wgtools/cPP-Tools/pull/44), and this was generally thought to be sufficient to get groups started. It was pointed out that this could also be done directly in HTML, but Brian had chosen to work in Asciidoctor for consistency at this point.

Next was a review of [#52](https://github.com/itc-wgtools/cPP-Tools/pull/52) which had been created to document the other cPPs or PP-Modules that could be used with the one created by the iTC. This was intended as a place to show the list of approved contents and what should go into the thinking (justifications, listings, etc), but the original request had been for something that would walk the iTC through how to decide on this. Brian thought though that this is likely to be difficult (to describe the criteria for making such a decision), and instead focused on how to record the decision publically. David thought this was sufficient as it would lay out what they should do.

The last PR to be reviewed was the major update to the github.io site [#53](https://github.com/itc-wgtools/cPP-Tools/pull/53). This was a major change to the guidance content and Brian merged an earlier PR so he could make this adjustment. The https://itc-wgtools.github.io/ site is currently loaded with the content from this PR. This incorporated many changes to the site, but largely was a move around of content into a folder structure that mirrors that created on the active site. Brian asked for some further reviews before be would merge the changes (Alan had already approved the changes). Brian walked through the new site layout so everyone could see how it worked and the new content pieces that were added. As part of this Brian also showed off the SFR examples page he had created for Issue [#39](https://github.com/itc-wgtools/cPP-Tools/issues/39).

The call then moved into a discussion about using Template repositories to help new iTCs get setup. Brian had opened a Issue [#54](https://github.com/itc-wgtools/cPP-Tools/issues/54) asking about how many repositories an iTC would need. His thinking was 3, one for the documents, one for the github.io site, and one for the back-end iTC admin docs (like policies, ESR, etc). He thought that a WG could first create the admin repository to work on those docs, then add the github.io site for status, and then once the WG becomes an iTC, they could create the document repository. Brian is working on creating template repositories that can be used to copy files and structure quickly to get started. He has run into an issue copying labels and is working on a way to handle that. He showed off some templates that had been created for filling out change requests to help new people fill out the right information (the specific requests may need to be adjusted over time, but this has a starting set). He will work on updating the guidance docs for this once he has it completed.

Brian then showed the admonition block examples he had created and posted for Issue [#38](https://github.com/itc-wgtools/cPP-Tools/issues/38). He found some mistakes while showing the cPP (most likely a misspelling), but showed how it would work and why.

Brian showed off the Projects feature he has started using in the [repository](https://github.com/itc-wgtools/cPP-Tools/projects) and how he thought that this could be used for some portion of the maintenance cycle as laid out by the ND iTC. The thinking is that this could be useful. Brian is looking at how to add some additional automation to the basic features already there and will update the process as he can make it work.

Brian asked that the open PRs be reviewed and approved soon so they could be finalized in preparation for the ICCC. He is going to try to get a PPT out next Tuesday based on this work.

At the end of the call, David brought up that the Establishing iTCs document editing he is starting to work on. He said he has started to work on the conversion of the existing document into Asciidoctor and then we would be able to have it posted for editing. He mentioned that he thinks he wanted to talk about this during the CCUF/CCDB joint session and asked if Brian could help him with the presentation to answer questions about the editing process or how these things can be handled through GitHub.

The next call will be on September 11 at 11am EDT.

The call ended at 12:04pm EDT.