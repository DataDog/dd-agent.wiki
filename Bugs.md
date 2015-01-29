So you found a bug in the agent? Don't hesitate to file it, we really need this input to keep improving the code for all environments.

## Specific check bug
_You installed a check but it's not working? or maybe not working as expected?_

**Run down this checklist to file a bug!**

- [ ] Quickly look around if [opened bugs](https://github.com/DataDog/dd-agent/issues?q=is%3Aissue+label%3Achecks+) already describe your situation.
  - [ ] If there is one, don't hesitate to give more details about your case on it (and reopen it), following the next steps.
  - [ ] If there is none, time to create a [new issue](https://github.com/DataDog/dd-agent/issues/new)
- [ ] Name your bug **using this [convention](Conventions#github-titles)** (so much easier for us to triage)
- [ ] These information are often useful, try to include them as well:
  * agent version you are running, [get it here](Debugging tips#Check Agent Version)
  * platform, OS version you run
  * version of the software you run the check against
  * YAML file of the check configuration (please redact the credentials if any)
  * exact stack traces or exceptions, [get them here](Debugging tips#See exceptions)
  * any info you find relevant actually :neckbeard: 

- [ ] Assign any relevant [GitHub labels](Conventions#GitHub labels)
- [ ] Submit it! Thanks