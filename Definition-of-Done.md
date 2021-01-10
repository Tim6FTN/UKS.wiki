## Definition of Done (DoD)

> This page describes a list of conditions that **must** be satisfied so that a work item _(i.e. task)_ can be marked as Done, and the delivered increment marked as successful.

#### 1. Source code has been written for the work item related feature.
#### 2. A code clean-up is performed, involving following criteria:
* All unused, unreachable or commented-out code is removed.
* All public members have written and up to date documentation.
* Naming of classes, methods, variables, parameters etc. is reviewed. It's ensured that all naming is in accordance with language conventions and best practices. All spelling errors are fixed.
* Trivial code duplication and unnecessary indentation levels are cleaned up.
* The written code is in line with the language coding standards and best practices.
#### 3. All projects build successfully in the local environment without any warnings or errors.
#### 4. All unit tests are passing. The increment passes SonarCube checks with no _critical_ errors and the code coverage stays the same or gets higher.
#### 5. Smoke testing is performed - the implemented functionality has been manually tested and verified for correctness.
#### 6. It's ensured that the acceptance criteria of the work item is fulfilled.
#### 7. It's ensured that the increment meets agreed engineering standards, architectural guidelines and UX standards.
#### 8. A descriptive commit message has been written and the code was committed successfully to the repository.
#### 9. A pull request has been opened, named and described properly.
#### 10. At least one team member has performed a detailed peer code review and approved the changes.
#### 11. All known bugs are either reported or resolved.
#### 12. The pull request has been merged to the *dev* branch and the work item has been marked as *Done*.
