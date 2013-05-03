## Creating Issues    

_You must be signed in before you can submit an Issue._

1. Under the "blackberry-vsplugin/vsplugin-ndk” repository, click on the Issues tab and click the New Issue button.
1. Enter an appropriately descriptive Title for the Issue.
1. In the body of the Issue give as much detail concerning the defect as possible. 

 Minimum requirements for a valid Issue:
  * Plug-in Version; SDK version
  * Visual Studio Version
  * Steps to reproduce
  * Expected behavior
  * Actual behavior
  * User environment (OS version, device type, device OS version)

 Optional:  
   * Project files (if possible)  
<br>
4. Click Submit new issue


_Note:_ If minimum requirements to submit an issue are not fulfilled, the issue will be sent back to the Originator to properly fill out missing information.

## Analyzing and Scheduling Issues (Development, the Test team, Product and Project Management)

1.	During Issue assessment, the Development, Product, and Test teams will discuss and set the initial priority level ([P1, P2, P3](https://github.com/blackberry/VSPlugin/wiki/Label-Index))
2.	Depending on the priority, the Issue can be:

* Assigned to Development for resolution
* Placed in the backlog for future consideration

2.	If the Issue is found to be a duplicate, then the Duplicate label will be applied to the Issue and the Issue will be closed.

## Fixing Issues (Development)

1. When the Issue is created, the Development team needs to verify that the Issue is reproducible, working with the Test team if necessary. If the Issue is not reproducible, the Not Reproducible label is applied.
1. When the Development team has finished coding, and completed unit testing and integration of the fix, the Test team may be asked to verify the Issue. As this is NOT a Blac[see Branch Definitions](https://github.com/blackberry/VSPlugin/wiki/Branch-Definitions)kBerry official release, the Issue cannot be marked Completed. This testing is intended to catch Verification Failed issues.
1. When the Issue is fixed to the satisfaction of the Development team, a pull request is issued and the fix merged into the Next branch of code ([see Branch Definitions](https://github.com/blackberry/VSPlugin/wiki/Branch-Definitions))
1. A new BlackBerry official release can be generated creating a new installer with the fixes included. The included Issues are marked with the Completed label.
1. The Completed label indicates to the Test team that the Issue is ready for verification. The Issue will also be assigned to the Test team lead. 

## Verifying and Closing Issues (Test team)

1. When the Test team receives a new BlackBerry official release build, the Issues to be verified are marked with the Completed label.
1. If an Issue fails verification, the Issue is labeled Verification Failed and re-assigned back to the Development team.
1. If an Issue passes verification, the Issue is closed. 

_Note:_ To keep all communication related to an Issue together, use the comment section of the specific Issue. 

***
### [Product Issues](https://github.com/blackberry/VSPlugin/wiki/Product-Issues) | [Home](https://github.com/blackberry/VSPlugin/wiki) | [Label Index](https://github.com/blackberry/VSPlugin/wiki/Label-Index)