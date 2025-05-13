DIBB's code review culture seeks to ensure we merge high quality code quickly. It's every developer's responsibility to balance the needs of quality and speed when working against timelines and product goals. To help with this, below are some recommended guidelines (not hard-and-fast rules). In all cases, use your discretion when making decisions!

Reviewers should approve a PR once it definitely improves the overall system, even if the PR isn’t perfect. Substance should always take precedence over style, understanding that style comments are welcome as long as they are [denoted as nits](https://google.github.io/eng-practices/review/reviewer/standard.html#:~:text=Reviewers%20should%20always%20feel%20free%20to%20leave%20comments%20expressing%20that%20something%20could%20be%20better%2C%20but%20if%20it%E2%80%99s%20not%20very%20important%2C%20prefix%20it%20with%20something%20like%20%E2%80%9CNit%3A%20%E2%80%9C%20to%20let%20the%20author%20know%20that%20it%E2%80%99s%20just%20a%20point%20of%20polish%20that%20they%20could%20choose%20to%20ignore). Reserve the blocking / requesting changes functionality when an important bug / security implication is introduced that definitely needs to be changed before merging.

Use code reviews to spread knowledge about the codebase, best practices, and other learnings around. As of this writing, the engineering team has decided that if something straddles the fence between a nit and a required change, we should err on the side of improving code quality rather than speed. In other words, reviewers should over-communicate in the comments! If something crossed your mind, sparked a question, or if you have a suggestion, leave it in the PR thread so the requester can learn. As a requester, take these comments graciously and give more context (ie "we have a parallel PR that will address this issue" or "this PR is getting too big / has been out too long so I'll address this in a followup") or fix them.

Code reviews should be done quickly so as to optimize the overall velocity of the development team, even if it comes at the cost of individual developer velocity. This optimization ensures the team is shipping high-quality software as fast as possible, even if individual developers move more slowly. The below list is how you should prioritize your time.

1. User support escalations
2. Code review
3. Writing new code
4. Dependabot PRs (maintain 1 week turnaround time)
5. Personal discretion trumps everything

If a higher priority item comes in while you're in the middle of a focused task, the above list doesn't mean you should interrupt yourself (unless it's an urgent on-call page). Instead, finish what you're working on and prioritize the next task (eg after lunch, a meeting, or a break) according to the above ordering.

When submitting a PR, make sure all the automated checks are passing before requesting reviewers! It's awkward to request reviewers and have them give the green check, only to have a failing test, push a change, and require a new round of reviews. We strongly recommend using the draft PR functionality before requesting reviewers so that PR's run in CI at least once, just to make sure you didn't accidentally cause a test to fail that you weren't aware of. Reviewers have the right to not review PR's if any of the automated checks are failing.

Also make sure your PR title uses the [conventional commit style](https://cheatsheets.zip/conventional-commits) and your PR description is filled out with the details your reviewer will need to understand the context of the PR.

In a code review, you should make sure that:

* The code is well-designed / is clean.
* The reviewer (you) has read and understands what's happening (if not, ask questions!).
* Reasonable tests are written and well designed
* The code has been run / smoke tested and it fixes the problem we're trying to solve / is on the ticket
* The code follows existing style guidelines and best practices
* Comments left are clear, useful, and mostly explain why instead of what.
* Check for security implications of the PR
* Make sure the PR does not contain sensitive information like secret keys or passwords or risk logging them
* If the code introduces new processes and/or are major architecture changes, that they're documented in the README and/or guide as appropriate.
* We try and stick with the 1 PR, 1 thesis rule in that each PR should accomplish one thing. If the PR is too big and unwieldy a reviewer might ask you to break it apart into smaller PRs. (Sometimes this is not feasible so please leave code comments to flag to reviewers areas you want special attention or to explain parts of the code).

Further reading /gathered resources are available below:

* [How to make your code reviewer fall in love with you](https://mtlynch.io/code-review-love/)
* [Conventional comments](https://conventionalcomments.org/)
* Google's [Typescript](https://google.github.io/styleguide/tsguide.html) style guide

## Git details
The convention for branch naming on this project is {initials}/{short-description}. This makes it easier for other developers to find your changes.

For all changes, please ensure the PR description is completed before sending out for review. If you're making UI changes, make sure to screenshot and get approval from a designer or product manager, in addition to engineers.