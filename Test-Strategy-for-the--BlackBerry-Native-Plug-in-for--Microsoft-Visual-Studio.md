### Purpose
To define the process for testing features in the BlackBerry Native Plug-in for Microsoft Visual Studio
Audience
Developers who use the open source project and may want to contribute to the project
### Test deliverables
* Test cases
* Test strategy document (this document)
* Test execution results
* Recommendation for release

### Product requirements management process
See [“Looking for our roadmap?”](https://github.com/blackberry/VSPlugin/wiki/Looking-for-our-roadmap%3F) section. 

### Project deliverables
Stand alone Windows installer for Windows as an executable file which conducts installation of all required dependencies and allows user to set all required settings.

### Test entry criteria
* BlackBerry Official Release build 
* Development team testing of build completed
* Development team testing results posted 
* Release Notes (listing new functionality, issue fixes, known limitations) issued

### Test exit criteria
Prior to release to external test users, all planned testing will be completed and the defect status must comply with the following: 

* External beta releases:
 * No Priority 1 issues
 * Limited number of Priority 2 issues allowed per component according to Triage decision
* Gold releases:
 * No Priority 1 or Priority 2 issues

### Communicating results process
An email is sent to internal BlackBerry stakeholders with a link to a summary of the testing results.

### Assumptions
The plug-in is supported and tested only on Microsoft Visual Studio 2010 (with the latest service packs) running Windows 7 and 8.

### Dependencies
This project relies on Microsoft Visual Studio and its underlying structure (like GDB) for its operation. Some issues are beyond the scope of this project to fix and may require a patch or update from Microsoft at some point in the future.

### Risks
No known risks.

### Test Cases
Test Cases are used by the Test team to validate the features of the plug-in. Test Cases are created based on the acceptance criteria in each User Story. Each test case should validate one verification point. Each Test Case is reviewed and approved by the Development team to ensure that it is valid and verifies the appropriate point. 

Test Cases are currently managed internally. 

### Test coverage
There are three levels of test coverage. The requirements for each level are as follows:
* **Sanity** (15% coverage): Install the plug-in, create a project, launch on a device and simulator, attach the debugger, hit a breakpoint, and step over
* **Limited Regression** (50% coverage): Sanity testing plus a set of basic functional Test Cases from all areas which are determined on a case by case basis
* **Full Regression** (80% coverage): Limited Regression testing plus a set of extended functional Test Cases which are determined on a case by case basis

### Scope of testing
The testing environment for MS Visual Studio 2010 consists of: 

**Table 1: OS and device configurations**

|           | PlayBook Devices  | PlayBook Simulator  | Z10 Devices  | Z10 Simulator  | Q10 Devices  | Q10 Simulator  | Q5 Devices |
|:---------:|:-----:| :----:|:-----:|:-----:|:-----:|:-----:|:-----:|