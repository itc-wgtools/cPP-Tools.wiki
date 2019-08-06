These are just notes from producing output in Asciidoctor to remember when creating the admin guide

* when generating HTML, use "-a toc=left" to place the TOC on the left in its own frame/bar so it isn't in the middle of the document
* remember to use "-r asciidoctor-diagram" when generating output that contains ditaa (or any other interpreted ASCII art thing)
  * this works for both HTML and PDF, and should probably just be part of the normal process so it is always covered
* use "-r notice-block" to get the custom admonition blocks to properly show up.
