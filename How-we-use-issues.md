## What's an issue?

An issue is usually either a bug report, or a new feature. A bug report means something should be working, but has stopped working in some way. A new feature means adding something that is currently impossible.

In our (issue queue)[https://github.com/openscholar/openscholar/issues], you can easily browse OPEN and CLOSED issues.

### OPEN issues:

Until an OPEN issue has one of the following statuses, it is still being determined how to handle the bug report or feature request. Once a direction has been determined, an issue is assigned to a [contributor](https://github.com/openscholar/openscholar/contributors), added to a [milestone with a date](https://github.com/openscholar/openscholar/issues/milestones), and follows this life cycle:

* **In dev**
  - Means the bug or feature requires more code before completed.
  - Developers add this status to all issues they are *currently working on*.
* **Needs Review** (optional)
  - Means the code changes on this issue need to be reviewed by another person.
  - Developers add this status to any issues with *significant changes, or possible side-effects*.***
* **Needs QA**
  - Means the code needs to be tested by another person.
  - Developers add this status to all issues once they have *tested it works themselves*. 
* **Fixed**
  - Means the bugfix or feature is completed, but *not deployed to all environments yet*.
  - QA/Reviewers add this to issues when both "Needs QA" and "Needs review" are removed.
  - **Important**: Whenever a branch is deployed to a production environment, developers look through all their OPEN **fixed** issues in that branch, and update the issue to indicate in which environments it is live.
  - Only close **Fixed** issues once they have been deployed to ALL production environments.

***Currently, most people do NOT re-assign to the reviewer or QA tester when the issue status changes. This might be a good idea.

### CLOSED issues

* **Fixed**
  - Means the bugfix or feature is available in all production environments.

If there is no "Fixed" status on a closed issue, it may not have been 

## Additional Info

* **RT**
  - Means there is a Remedy Ticket for this issue, and requires following up.
  - RT owners add a link at the top of issue description like:
  - **Important**: When closing a fixed ticket with the **RT** tag, the assignee should go to the ticket and follow up, or inform someone else to follow up and resolve the RT ticket. 

**RT** https://help.hmdc.harvard.edu/Ticket/Display.html?id=153532

## Other optional stuff

#### Version
Note: By default, all open tickets are in the 3.x (master/dev) branch.<br/>
For hotfix or version-specific issues only, add the appropriate tag.<br/>
i.e. [version: 3.2]

#### Reviewer
i.e. @mpetrovic Review commits: acf089b6 ff0924e4

#### QA tester
i.e. @cfirth1005 QA

#### QA Steps
i.e. 

1. on latest 3.x branch, clear caches
1. create a node
1. **Test**: the node saves without an error.

#### Pending (status)
i.e. [status: pending] cannot test until issue #1 is resolved.