**Master Branch**

The master branch contains the latest production release (stable) of the source code. It is fully tested by the Test team and is the same code that is used to build the officially released version available on the BlackBerry website.

**Next Branch**

The next branch contains the latest working release (possibly unstable) of the source code. The code is not fully tested and has passed unit tests only. At some point a full regression test cycle will be performed on the next branch and the code promoted to the master branch.

**Feature Branches**

A feature branches contain the code changes required to implement specific features or issues being worked on for the next release (unstable) These branches are denoted by the following naming scheme in the repository (next-### where ### is the related Issue number). When implementation is complete the branch is unit and integration tested and then merged into the ‘next’ branch.


***
### [Label Index ](https://github.com/blackberry/VSPlugin/wiki/Label-Index) | [Home](https://github.com/blackberry/VSPlugin/wiki)