Feb. 6, 12:30pm EST via conference call

**Attendees**
- Brian Wood, Samsung
- Michael Vogel, Hauwei
- Mark Jackson, Cisco
- Michael McKay, VMWare

**Notes**
- First point was some background as to the purpose of the group, to ideally create a “tools package” that could be used by any iTC (new or existing) to manage the creation and maintenance of the cPP and Supporting Documents
  - There was a discussion about some of the ways the iTCs are working now and the general pain points associated with each:
    - OnlyOffice & Word – track changes is great, but over time is tough to keep, and comments get lost over time. Sometimes OnlyOffice kills the changes or the tracking. Also needs someone to collect and merge comments/edits so things have to be very deliberate (waterfall vs agile)
    - Google Docs – tracking changes and comments is fine, but formatting can be dicey and long comments can be a pain to track
    - GitHub – can be scary for non-developers (most of us), and isn’t a nice WYSIWYG editor
- There was a discussion about what we feel we need to have in any tools
  - Ability to work on documents with multiple people
  - Not needing to have big “merge” sessions for multiple documents into one
  - Issue/comment tracking
  - Private area to work on sensitive content (i.e. IT decisions)
  - Way to publish to CC Portal (automated or manual) or wherever docs and decisions should be placed
- A question was then asked about whether the PP format “working” or should it be changed?
  - Is the current format, beyond the specific requirements to meet CC, setup to be usable by the broader community?
  - This led to a comment about the Automation testing group 
    - They would like something that can be output as machine-readable. Today the docs are all published as PDF or DOC (or straight HTML in some cases, which is probably better), and these aren’t easy to deal with for automated testing
    - I wondered if asciidoc (a markdown format supported by GitHub) work for this though I didn’t mention this out loud
    - This should be considered for future collaboration
- Is comment tracking or release management more important was then asked?
  - GitHub has good issue tracking and can tie to the location in the file
  - Bugzilla has good tracking, but not tied to revisions (i.e. documents)
  - It was agreed generally that we need issue tracking tied to release management, not independent of each other
- The group agreed that the main capabilities that are needed for tools:
  - Issue/comment tracking
  - Multiple person editing
    - Some level of RBAC to control this, ideally
  - Rich output capabilities (i.e. PDF, DOC, HTML) without huge effort
  - “simple” editing (i.e. don’t scare the non-developer away)
  - A way to work on IT work that can be restricted away from the main group before being published
- The stated goal for the group would be to provide the following:
  - Tool recommendations
    - Sites/services to use for creating/managing the docs
  - Tool Guides
    - Admin guide about how the setup the tools
    - User guide for basic outline to use the tools
  - Workflow recommendations (later phase?)
    - Outlines for things like how to do approvals for release, IT, etc
- The initial focus of the group will be on looking at GitHub and how it may be used by an iTC
  - The thinking is that focusing on one tool now (and the one that seems most likely to work right now) is that this will produce output faster that we may be able to get real feedback on
  - On the next call Brian will walk through some of the work the Biometrics iTC is doing to show how it may work
  - A following call will walk through some of the older IT work from the Network iTC to think about how that may (or may not) work within GitHub.

Brian will send out a Doodle to schedule the next call sometime in the weeks of February 18 or 25.

The call ended at 1:20pm EST.

