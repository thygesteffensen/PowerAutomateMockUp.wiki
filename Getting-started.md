## Disclaimer

When using Power Automate Mock Up, each flow should be considered as a unit, and not each action on said flow. Assertion should be made on affects of outside systems rather than the output, since most flows don't output the "important" stuff.

E.g., a flow could be set up to e-mail the lead responsible, when said lead enters a new phase. This flow would be triggered by a change in dataverse and the assertion would be that an e-mail is sent. How it constructs or sends the e-mail should not matter, only that the e-mail is sent and maybe the content of the e-mail, the recipient or maybe the subject. 


## Getting started

1. Install Power Automate Mock Up:

   `$ dotnet add package PowerAutomateMockUp` [nuget.org](https://www.nuget.org/packages/PowerAutomateMockUp)

2. Download you flows

3. Setup the runner

4. "Mock" actions not yet supported