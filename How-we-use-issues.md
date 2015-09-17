## What's an issue?

An issue is usually either a bug report, or a new feature. A bug report means something should be working, but has stopped working in some way. A new feature means adding something that is currently impossible.

In our [issue queue](https://github.com/openscholar/openscholar/issues), you can easily browse OPEN and CLOSED issues.

### Workflow
### Deprecated Please see - [Updated Workflow](Developing for Openscholar)

#### 1 Add

1. Anyone: **Search** existing issues before adding a new issue. Someone else may have already added a similar issue.
1. Anyone: **Add** a new issue. If you have privileges to assign someone, assign new issues to @ferdi.
1. Anyone: (Optional) **Write** the Remedy Ticket ID number in the issue description if a user reported the issue in RT.

#### 2 Develop

1. Developer: **Tag** the issue with **[status: in dev]** when you begin dev work.
1. Developer: **Work** on a local branch named the issue number, i.e. `git checkout -b 1243`.
1. Developer: **Push** your local branch when it is ready for review, i.e. `git push -u origin 1243`.
1. Developer: On GitHub, **create a Pull Request** for your pushed branch, **write** the issue number in the new Pull Request's description. i.e. '#1243', and assign to @ferdi.
1. Reviewer: **Review** code changes & provide feedback until good to merge.
1. Reviewer: **Merge** the code.
1. Developer: **Tag** the original issue with **[status: needs qa]** and provide steps.

#### 3 Resolve

1. QA: **Test** the changes, and tag the issue with **[status: in dev]** if more work needed.
1. QA: **Tag** the issue with **[status: fixed]**
1. QA: **Close** the issue once verified on all production environments (at the end of a release).
1. Anyone: If there was a Remedy Ticket ID number in the issue, follow up with the reporting user on RT.

### OPEN issues:

Until an OPEN issue has one of the following statuses, it is still being determined how to handle the bug report or feature request. Once a direction has been determined, an issue is assigned to a [contributor](https://github.com/openscholar/openscholar/contributors), added to a [milestone with a date](https://github.com/openscholar/openscholar/issues/milestones), and follows this life cycle:

* **In dev**
  - Means the bug or feature requires more code before completed.
  - Developers create a local git branch named with the issue number.
  - Developers create a Pull Request (PR) when code is ready to review & merge.
  - **Important**: Write the issue number at the top of the PR description for easy reference.
* **Needs QA**
  - Means the code is merged into dev (3.x) and needs to be tested by another person.
  - Reviewers add this status to all issues once the PR is merged. 
* **Fixed**
  - Means the bugfix or feature is completed, but *not deployed to all environments yet*.
  - QA/Reviewers add this to issues when both "Needs QA" and "Needs review" are removed.
  - **Important**: Whenever a branch is deployed to a production environment, developers look through all their OPEN **fixed** issues in that branch, and update the issue to indicate in which environments it is live.
  - Only close **Fixed** issues once they have been deployed to ALL production environments.

***Currently, most people do NOT re-assign to the reviewer or QA tester when the issue status changes. This might be a good idea.

### CLOSED issues

* **Fixed**
  - Means the bugfix or feature is available in all production environments.

### OPEN Pull Requests
  - Means the code changes have not been merged yet.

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