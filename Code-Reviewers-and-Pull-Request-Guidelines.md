This page describes the roles in a Pull Request (PR), guidelines for what is expected from code reviewers, how to become one, and guidelines of what is expected from someone that submits code.

### Code contributor:
-  will be just that, the person that submits a PR.

### PR Guidelines for a code contributor
- describe functional changes
- describe how to test the change
- describe refactoring that was done
- if UI changes were made, include screen shots giving an overview of how things look

### Code reviewer role:
-  would have write access
-  be responsible for shepherding PRs, and hitting the merge button at the appropriate time.

### Requirements for someone to become a code reviewer
- contribute some code
- provide valuable code reviews
- sustained engagement over at least a few months

### PR Merge Guidelines

At least one code reviewer must:
- try out any functional changes
- do a thorough code check
Before merge:
- all comments questions should be answered/addressed

Avoid self merges:
- contributors of a PR should not be considered as reviewers when it comes to their own PRs
- the reasoning for self merges should always be explicitly indicated
- The following are the exceptions to no self merges:
 - things that are more urgent, people waiting for a bug fix, people waiting to test
 - build process items
 - things that are just much easier to test when merged to master  (for example they only kick in when merging to master as well)
