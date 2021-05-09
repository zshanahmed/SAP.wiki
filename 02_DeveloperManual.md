# Intent
This page is intended to help provide a guide to users and, primarily, developers navigate and interpret the content found in our repository. It is also intended to provide the resources to locate more information should someone wish to look up more.

# Wiki page naming protocol
> Wiki pages shall start with a ##_ prefix. 

The first digit represents the sprint number (i.e. like a chapter in a book):
- 0x Global project documents
- 1x Sprint 1 documents
- 2x Sprint 2 documents
- 3x Sprint 3 documents
- 4x Sprint 4 documents
- 5x Sprint 5 documents
- 6x Sprint 6 documents

The second digit represents a subdocument for that sprint (i.e. like a subsection of a chapter).

## External Tools

### ZenHub
> [ZenHub Master Page](https://app.zenhub.com/workspaces/sep-team-5-5c539449d9d1826f38fa10a3/boards?repos=166101917)

ZenHub is a free for public use service integrated directly into GitHub. By simply extending from GitHub, this service has up-to-date and accurate information to use in our burndown charts, velocity tracking, and release reports. It also helps us organize our tasks and project by being able to break down more complex tasks into epics and by establishing dependencies and roadblocks. Our scrum meetings are also heightened by being able to use the ZenHub lanes to track the status of our tasks.

### CodeCov
> [CodeCov Reports Master Page](https://codecov.io/gh/dummyorg/dummyproj)

CodeCov is a free for public use hosted service that promotes proper code coverage throughout a project. It receives code coverage reports from each Travis CI build to the project and stores the data and visual representations of the data throughout time. It also will update the build to fail if less than our required coverage is met, ensuring that our testing requirements are met without developers having to run and update the coverage folders to check.

### Sentry
> [Sentry](https://github.com/getsentry/sentry-python/tree/master/examples/tracing)

Sentry's SDK hooks into your runtime environment and automatically reports errors, exceptions, and rejections. The most common form of capturing is to capture errors. What can be captured as an error varies by platform. In general, if you have something that looks like an exception, it can be captured. For some SDKs, you can also omit the argument to capture_exception and Sentry will attempt to capture the current exception. It is also useful for manual reporting of errors or messages to Sentry.

### Travis CI
> [Travis CI Master Page](https://travis-ci.org/dummyorg/dummyproj)

Travis CI is a free for public use hosted continuous integration service used to build and test projects hosted at GitHub. It automatically detects when pull requests are made in our repository and then build and tests the project's frontend and backend on that branch. If the build or tests fail, it prohibits the merge from being made, which allows for developers to have instant feedback about the integrity of their pull request while protecting master from breaking code. On successes, it updates the code coverage on CodeCov automatically, allowing for, again, instant and easy tracking of the code coverage throughout the project.

## Contacts and Roles

If you have inquiries or need assistance with the following parts of this project, be sure to contact the following people for the appropriate areas of your concerns. They will do their best to either assist with your inquiry or direct you to another person who can. (All members of the team will be responsible for being knowledgable in all of these areas, but the listed members will be the main point of contact, with the supports being the designated backup specialists.)

- Product Owner - Elias Shaeffer
- Scrum Master - Asad mahmood (Sprint 1)
- Product Direction and Ownership, Acceptance Testing, Test User Involvement - Elias Shaeffer
- Scribe Nam Le (Sprint 1)

## Coding Style Guide

This section describes the coding style to be used for our project.

* No end of line white space
* Indentation is only done with tab characters
* Any public values (variables, functions, etc) should be in Pascal Case / upper camel case (i.e. FooBar)
* Any internal values (variables, functions, etc) should be in Dromedary case / lower camel case (i.e. fooBar)
* Any private or protected values (variables, functions, etc) should be in Dromedary case / lower camel case but preceded by an underscore (i.e. _fooBar)
* Names of values (variables, functions, etc) will not be just of single letters (or any other small denomination of letters or symbols). All names will be descriptive and meaningful.
* While naming values (variables, functions, etc), acronyms will be spelled out in all caps for readability.
* No more than 3 blank lines in a row.
* No more than 3 blank lines at the end of the file


## Response Time Guide



## Issue Creation
Issues will be written in the [typical user story format](https://www.mountaingoatsoftware.com/agile/user-stories), which is 'As a [type of user], I want/would like [some kind of goal], so that [some reason]. This is mandated by the use of a GitHub issue template, with the addition of an 'additional information' category for either reference material or additional information that could not easily be captured into the user story itself.

<< other issue creation guildelines>>>

## Issues Labels

Issues will be used to implement an Agile Project Management system within GitHub: 

[Zenhub - Agile Project Management user guide](https://www.zenhub.com/book/github-project-management)

All issues need to have one label from the T[1-3]-* label set, and one label from the S[1-4]-* label set. All non-bug related issues should also be associated with an Epic, or greater feature set.


|  Label Name     |   Label Color       | Label Description |
|-----------------|---------------------|-------------------|
|T1-Defect	  | #ffd500    | This label is for bugs found in the current development or production code |
|T2-Enhancement	  | #ffe4e9    | This label is for features or add-ons that will improve the performance of the application, but are not a part of the core functionalities outlined by the tasks |
|T3-Task	  | #0000FF    | This label is for a core functionality to implement |
|S1-Urgent	  | #FF0000    |  This label is for tasks that must be completed ASAP (within 24 hours) and require multiple team members' attention to complete and/or roadblocks the entire project |
|S2-High    	  | #FAA937    | This label is for tasks that are crucial roadblocks to the progression of the project |
|S3-Medium	  | #FFFCB5    | This label is for tasks that may block features, but the project can still function without it being completed for a while |
|S4-Low	          | #00FF00    | This label is for a task that either doesn't block tasks or that blocks tasks that are non-crucial and do not needed to be completed soon |
|C1-GUI           | #aaaaaa    | This label is to identify the task as primarily GUI related |
|C2-Testing       | #bbbbbb    | This label is to identify the task as primarily testing related |
|C3-Feature              | #cccccc           | This label is to identify the task are relating to a primary feature |
|C4-Administrivia              | #dddddd           | This label is to identify a task as non-coding related, but still required for the overall management of the project as a whole |

## Issue Completion
When a developer says they have finished their feature, they will need to create a PR and request reviews from at least 2 developers. Once the PR is merged, they can proceed to close the issue

## Acceptance Testing Feedback Conflict Resolution
During acceptance testing ...

## Point Assignment and Team Capacity
We assigned user stories point evenly between developers and based on their capacity/ competence.

## Procedure for Incomplete Tasks
At the end of a sprint, any unfinished user stories and issues will be automatically moved to the next sprint.

## ZenHub Lanes 

In order to organize our stories and manage our progress, we use several different lanes within Zenhub.

### Icebox
This lane contains features that won't be implemented anytime soon (in the next 3 sprints)

A task will move forward from the icebox once the team has decided that it is suitable to do in term of priority and cost.

### Backlog / To Do
This lane contains all tasks for the stories that need to be done for the current sprint.

A task will move forward from the backlog lane once the user story is being assigned and it is in progress under the assignees it has been assigned to.

### In Progress / Doing
This lane contains all tasks that are in progress and requires further work/testing to be considered completed.

A task will move forward from the in progress lane once the pull-request to it is being thoroughly reviewed and approved for its merge to master branch.

### Review / QA
This lane contains all tasks that are under review and the testing has not been completed yet.

A task will move back to in progress/doing if it is failing some tests or the code coverage is not enough (90%).

A task will move forward to done / accepted if it is passing all the tests and fulfill the acceptance criteria specified for it.

### Done / Accepted
This lane contains all tasks that are currently done and pass all the testing related to them and they fulfill the acceptance criteria specified.

A task will move back to in progress/doing if it is not passing all the tests or doesn't depict the specified criteria. It doesn't behave as the customer required it to be.

A task will move forward to closed if it has been merged to master branch after a thorough PR review by at least two reviewers.

### Closed
This lane contains all tasks that have been merged to main and their PR's have been closed after a thorough review by at least two reviewers. 

## Test Plan

TBB and BDD will be used for our test plan and choose code coverage as much as possible, but preferably we target a 90 percent of code coverage. We define our code coverage as the total number of lines visited by the test codes. 

Before we merge any changes to our main branch, they need to pass the tests. For BDD, we expect our customers will review our product and provide us feedbacks regarding whether its behaviors meet their expectation. A feature is "done" when it passes all tests and a minimum of two reviewers have verified code/changes before being merged into the main branch. Anyone can merge; it doesn't matter who created the pull request.

After every meeting with customers, tests need to be updated to match their new or modified expectations. Issues must be changed as well, but only if no one is assigned to it.

The following requirements will also be enforced for testing:
- Preferably 90% code coverage at all times
- All of written tests must pass at all times
- All of features must pass acceptance testing by the product owner, at least for MVP.

A more in-depth overview of the test plan is found here...

TDD plan: Django test suite, which is built on top of Python framework. For code coverage, the django-nose package is used.

BDD plan: pytest-bdd is used for step definitions and selenium for the web driver. BDD will use Chrome, Firefox, and Safari to test different browsers.
- [Selenium documentation](https://selenium-python.readthedocs.io/)
- [pytest-bdd documentation](https://pytest-bdd.readthedocs.io/en/stable/)

## Security
[python-csp](https://github.com/mozilla/django-csp)

## Performance testing
[how to write performance tests](https://testdriven.io/blog/django-performance-testing/)

 
## Task Acceptance Plans / Parallelization 

<< a few paragraphs >>

## Installation

The team will do their best to keep this section of the wiki up-to-date. If you still encounter issues, contact the team per the above roles and contact information.

### Before You Get Started

To install a local copy of the repository and ensure you can get the latest updates with ease, be sure to clone the project if you want to run any of the code manually.

```bash
# copy repository using git clone
git clone https://github.com/dummyorg/dummyproj.git
cd dummyproj

```

### Getting Started (End users)

Please refer to User Manual https://github.com/UIOWAjohnsonhj/001_SEP2021/wiki/08_UserManual


### Getting Started (Developers)

Please refer to various Wiki pages.

### Front End Installation / Execution

```bash
# From the applications main directory (dummyproj/)
# Navigate to the frontend folder

```

### Front End Exporting

```bash
# From the application's frontend directory (dummyproj/frontend)

# Option 1: (Native OS only unless additional packages installed)
# essentially `yarn compile` & create build with electron-builder for your native OS

```


### Back End Installation / Execution

```bash
# From the applications main directory (dummyproj/)

```

### Back End Exporting (Docker)

```bash
```

### Behavior Tests

run server in one terminal:
```
python manage.py runserver
```

In another terminal:
```
pytest
```

## What to Check
Verify that the following are valid
* all tests pass with no errors

## Other Information
### for mac
You need to install chromedrivers and geckodrivers. Easiest way to do this on mac is to use homebrew:
```
brew install chromedriver
brew install gecko
```
If running mac osx then you also need to run the following command:
```
xattr -d com.apple.quarantine /usr/local/bin/chromedrive
```
You also need to allow development mode in safari.
1. Open safari and in your task bar go to Safari>Prefrences...>Advanced and select 'Show Development menu in menu bar'
2. Select Develop>'Allow Remote Automation'

### Database Installation

### Server Deployment Instructions

## Useful background materials

* https://learnui.design/tools/data-color-picker.html#divergent
* https://help.github.com/articles/manually-creating-a-single-issue-template-for-your-repository/
* https://github.com/stevemao/github-issue-templates
* https://help.github.com/categories/managing-your-work-on-github/
* https://help.github.com/articles/closing-issues-using-keywords/
