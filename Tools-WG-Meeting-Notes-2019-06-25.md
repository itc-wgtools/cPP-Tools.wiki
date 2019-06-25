June 25, 12:00pm EDT via conference call

**Attendees**

* Brian Wood, Samsung
* Maureen Barry, Oracle
* Alan Sukert, Xerox
* Mark Kasulaitis, Corsec
* David Martin, NCSC

**Notes**

* The first topic was a review of the current PRs that have been submitted. Brian quickly showed what the PRs were (templates).
* The admin guide was also reviewed for its content. It was pointed out that the admin is expected to be someone who is likely more familiar with GitHub than the average user so the targeted instructions are likely not quick so step-by-step.
* During this discussion Issue [#30](https://github.com/itc-wgtools/cPP-Tools/issues/30) was created to note that we should look into how the cPP and SD can be created in a single document.
  * Brian pointed out that this is something NIAP has achieved with their XML schema, but that has its own issues. The thinking (right now) is that this could probably be handled by some sort of post-processing script if the proper markers were placed into the file. This will be added to the future investigations along with the automation pieces and how to integrate with the NIAP goals. 
* Brian pointed out the new [Dummy product](https://github.com/itc-wgtools/cPP-Tools/wiki/Dummy-iTC-for-Examples) that was based on Issue #22. The point here is to provide some consistency in the templates for names (to make it clear to the authors and so you can find things that should have been removed).
* Brian pointed out that he had published a v0.2Draft of the User Guide which can be seen both in the develop branch and in finished form at https://itc-wgtools.github.io/ (where both 0.1 and 0.2 are available). He tried to respond to the comments provided in [#21](https://github.com/itc-wgtools/cPP-Tools/issues/21), and that this should be reviewed. He would look at more examples after he returns from vacation.
* Based on the discussion about the user guide being published and having a public review document, some new points were added to the [Documents and Templates Needed](https://github.com/itc-wgtools/cPP-Tools/wiki/Documents-&-Templates-Needed) page. These included the addition of a default template for using github.io for public announcements as well as documentation on how to set this up for the administrator.
* Brian also reviewed the addition of a tool to help create ASCII diagrams for ditaa and showed the output.
* Brian reviewed PR [#28](https://github.com/itc-wgtools/cPP-Tools/pull/28) and talked about how it seemed that we need to work on the voting requirements. He felt there needs to be some examples about how to count votes since it wasn't completely clear. Maureen thought that the voting description may have come from ISO, and Brian said if anyone could point out where the language came from (or something to use to explain it), he would add it). 
  * He also mentioned that he thought there needed to be explicit language about allowing iTCs to come up with voting to suit their needs between a full, 2-week vote and consensus. He asked for any thoughts to be commented in the thread.
* Brian asked that everyone work on some reviews of the current PRs and approve them for merge into the develop branch. He also asked for further review of the new User Guide.

Based on group agreement, Brian will send out a Doodle to schedule a call the week of July 29.

The call ended at 12:51pm EDT