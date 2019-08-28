Most all changes should go through a code review.

Code is reviewed in the order it is submitted, older PRs before newer PRs.

Code is approved and merged if the answer is yes to the following questions:
- Does this update provide value?
- Is this update somewhat understandable?
- Is the needed documentation captured in code or when appropriate the commit comment? 
- Are all coding conventions followed?
- Are class, package, database names all well named?
- If there are existing tests, were they updated to include the new changes?
- Is the update well tested (either manually, but preferably automated)?


Code is commented on but still approved if:
- Could local variables or methods be slightly improved in their naming?
- Could the code syntax be written in a slightly cleaner way.


PR authors are generally expected to make updates to respond to comments or to comment if something is not being done. Reviewers should be careful to keep comments to within the scope of the intended changes and allow for follow-ups post merge.

PR authors should focus on code correctness, bug free updates, clean design. TripleA is a BRITTLE code base, every release sees subtle bugs. The goal is fast iterations with well made changes that do not introduce problems. An accumulation of bugs before release has been historically a major problem.