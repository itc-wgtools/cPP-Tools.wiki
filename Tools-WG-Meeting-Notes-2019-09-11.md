September 11, 11:00am EDT via conference call

**Attendees**

* Brian Wood, Samsung
* Mark Kasulaitis, Corsec
* Maureen Barry, Oracle
* David Martin, NCSC
* Fiona Pattinson, Apple

**Actions Items**
* Brian will send out links to the remaining Pull Requests for approvals to merge everything into Master so they can be copied into the template repositories
* At least 2 member will need to approve the Pull Requests for the cPP-Tools and iTC-Docs repositories to merge to master
* Brian will create a wiki page of "recommended external resources" and populate several of the items that had been discussed that may be of use for an iTC


**Notes**
The call started with a review of the [documentation list](https://github.com/itc-wgtools/cPP-Tools/wiki/Documents-&-Templates-Needed) and what was needed for the first version of the output. At this point the only thing still explicitly needed is an overview document that will list out what all the individual files are and where to find them. This may end up being split into multiple pieces (small versions in each repository and a larger one on the main site). It was also pointed out that it would be useful to have one explicitly for the Tools WG as well.

Next topic was a quick review of PR [#27](https://github.com/itc-wgtools/cPP-Tools/pull/27) about the ESR updates. This was accepted by the group and merged by Brian.

Brian then went through the new repositories that he had created, showing the full list of repositories within the organization at this point. He then explained the purposes of them.

* *-Template: these are the new template repositories that will be used by an iTC to get all the templates in a manner to start work
* repo-label: this is related to the template repositories to create standard labels (which the new issue templates also rely on)
* itc_gentools: this repository has the Ruby scripts for creating the HTML/PDF output from the Asciidoctor files. This also includes instructions about creating new admonition types.
* iTC-Docs: this is a new repository for all the iTC templates (not the cPP and related docs). This was created to help separate what needed to be placed into the various template repositories.

While looking at the [New-iTC-Template](https://github.com/itc-wgtools/New-iTC-Template) Brian reviewed the templates that were created for new issues to help new members provide the information needed when requesting enhancements to the cPP/SD/PPC. The group agreed the text seemed fine for now. It was pointed out that along with the template files, these issue templates would also be copied to the new repository.

Brian also showed the updated guidance instructions that pointed out using the template repositories and the new issue selections.

Brian review the new [iTC Workflow](https://itc-wgtools.github.io/admin-guide/iTC-Workflow.html) page to provide some guidance to a new iTC as to when to create the various repositories.

Brian explained that while creating the repo-labels script he was unable to figure out exactly how best to support the maintenance process at this point, but that the script was a starting point for it, and so he moved the maintenance to Phase 3 and will work on that after the ICCC. 

Brian then reviewed the Phase 2 project board for the open issues still listed there. Each issue was reviewed and then closed on agreement that the issue had been solved, at least to satisfaction at this point for version 1.

Brian then reviewed that the group needed to approve the Pull Requests for the cPP-Tools and iTC-Docs repositories to merge all the documents into Master. He would send out links to the proper Pull Requests so at least 2 people could approve them. He noted that he would need to move the just-approved ESR from the cPP-Tools repository to iTC-Docs and he would merge the changes after that was complete.

Brian noted that he expected the CCUF presentation to mainly be a live walk-through of the project, trying to show off how it would be able to be used.

Brian noted that a [Doodle](https://doodle.com/poll/i4bsyznwwxfsmyx2) had been sent out to look for a new standard conference call time to better meet everyone's needs. This would start on either the week of October 7 or 14 depending on discussions at the CCUF/ICCC.

The call ended at 12:06pm EDT.