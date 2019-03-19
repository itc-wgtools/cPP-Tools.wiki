Feb. 28, 10:00am EST via conference call

**Attendees**
- Brian Wood, Samsung
- Maureen Barry, Oracle
- Michael Vogel, Hauwei
- Mark Jackson, Cisco
- Michael McKay, VMWare

**Notes**
- Brian provided a look at how the Biometrics iTC is using github for managing the creation of the cPP and SD
- This led to a discussion about the “language” for creating the documents
  - The Biometrics iTC has moved to AsciiDoc from Markdown (github default) to provide more flexibility and capabilities
  - An example of the cPP that was output from AsciiDoc as a PDF was shown
    - It was brought up as to whether it would be possible to support Word or HTML
    - An application called pandoc can be used to create different types of output including DOCX, RTF and HTML in addition to PDF
  - Brian brought up as a comparison the XML being used by NIAP
    - The general consensus is that this is very powerful but likely to scare off most people from working on the documents
    - This is more targeted to developers (which few of the iTC people are), and either needs an IDE (such as Eclipse) or a specific XML editor (to get the WYSIWYG output), and most seem to cost a lot of money to purchase
  - A further option brought up is bikeshed (used by FIDO and designed for specification documents), but this is heavier and based on experience would require a lot more work on the output side to make things work (which is not desired)
  - Key points here were:
    - The language needs to be easy to follow and use
    - Templates should be provided to assist in getting started (like a blank cPP or SD)
    - The language needs to be able to be output into various formats so it can be easily used (such as in ST generation or in tools automation)
  - For existing iTCs, conversion from existing docs into AsciiDoc will also be important. The pandoc program seems to be useful here too, producing a general output that would get most of the way to the new format without starting from scratch.
    - This will have to be looked into, how to assist in migrations for existing work
- A new topic that was brought up was consistency and following the CC standards and how this could be added
  - Some examples were in consistency in the SFRs for assignments and selections and also the use of paragraph numbers in the document.
  - It was brought up that maybe AsciiDoc has support for user-defined codes which may be able to make these easier to handle.
    - This is something we will look into
  - If AsciiDoc cannot do it directly (i.e. provide enforcement) then guidance should be produced along with the templates to help with this part of the process.
- Brian brought up another idea about using one of several tools listed on the AsciiDoc site for simple diagram generation, things like the extended requirement hierarchy
  - The idea here was to provide a simple way to generate these diagrams that doesn’t require an external product (such as PPT or Visio) and depending on the language, may even be able to show what is going on in the document itself (some of these use Ascii art-style drawing)
  - This will be looked at some more to make a recommendation based on active development and ease of integration
- Everyone generally thought this approach to using github seems to be very promising
- The key output from this will need to be step-by-step guides that will make using github and AsciiDoc easy for everyone involved
- Brian has asked for time to have a face-to-face meeting in Rome at the CCUF and will also request time for a presentation about what we have started working on to get more input/feedback on the direction

The next call will look at what the Network iTC is doing in terms of decisions and ongoing maintenance today and how that could be migrated to github.

Brian will send out a Doodle to schedule the next call sometime in the weeks of March 12-14.

The call ended at 10:55am EST.

