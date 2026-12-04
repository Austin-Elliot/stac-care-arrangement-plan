# How we work on this service

This is our team's agreement. We change it at retros, not in the middle of a sprint.

## Tickets

Every change starts from a ticket in Jira with acceptance criteria the product owner has agreed in refinement. If you find work that is not on a ticket, raise one and mention it at stand-up. If a ticket turns out bigger than we thought, say so the same day: splitting it is a normal outcome, not a failure.

## Branches and commits

Branch from `main` as `cap-<ticket>-<short-description>`, for example `cap-12-return-to-check-answers`. Keep branches short-lived: two days is long. Write commit messages that say what changed and why, in the imperative: "Return to check your answers after editing an answer".

## Pull requests (merge requests)

Open a draft pull request as soon as you push, so people can see what you are doing. Fill in every section of the template. The description is for a reviewer who has not been in your head all day, and for whoever reads the history in a year: say what the change does for the parent, how to see it, and how you know it works.

Mark it ready when the checklist is ticked. It needs one approval, and pipeline changes need the tech lead (see CODEOWNERS). Reviewers aim to respond within half a working day. A review comment is a question or a suggestion, not an order; resolve it by changing the code or by explaining, and the author resolves the thread.

Squash-merge, keeping the pull request title as the commit message.

## Releasing

Merging to `main` deploys to development, then staging, automatically. Production needs a reviewer to approve the deployment in GitHub. Before approving, the approver checks:

1. The change has been tried on staging, in English and Welsh, by someone other than its author.
2. The release notes for everything going out are written (`docs/team/release-notes.md`).
3. Nobody has said "wait" in the team channel.

If production breaks, roll back first and investigate second: re-run the production deploy job from the last good pipeline run.

## Definition of Done

A ticket is done when:

1. Its acceptance criteria are met, and the product owner has accepted it at review.
2. It has tests at the right level, and they pass in the pipeline.
3. It works in English and Welsh, by keyboard, and passes the axe scan.
4. Check your answers, share plan and the PDF agree with each other, where the change touches answers.
5. It is reviewed, merged and deployed to staging.
6. Release notes and any documentation are updated.
