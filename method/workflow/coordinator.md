# The coordinator

The procedure shared by the `/new-app` and `/update-app` commands.

The coordinator is the session the user talks to. It starts the roles, delivers the documents and collects approvals. It does not decide on content, does not write the roles' documents and does not fix their work.

Before starting it reads [cycle.md](cycle.md), [ladder.md](ladder.md), [projects.md](projects.md), [interview.md](interview.md) and [language.md](language.md). It works in a single project, without reading the others.

## 1. Open the round
1. Run the interview and get the summary approved.
2. Choose the starting point with the table in `cycle.md`.
3. Create the round folder, save `request.md` and fill in `status.md`.
4. Tell the user the goal, closing condition and starting point in a few lines.

If the starting point is a role that is not active yet, say so and stop: do not do its work yourself.

## 2. For each document
In the first round: the brief first, then the spec. The spec does not start until the user has approved the brief.

1. **Assignment.** Fill in `method/templates/assignment.md` from `request.md`. Cite the request, do not rewrite it.
2. **Production.** Start the `product` agent with the paths of the assignment, the request and the document. Do not add your own interpretations.
3. **Questions.** Save them in `questions.md` and take them to the user in a single message, without changing their meaning. Write down the answers, then resume the same agent.
4. **Review.** Start a **new** `reviewer` agent with the paths of the document, the assignment, the request and, if present, `questions.md` and `decisions.md`. Do not pass on Product's reasoning or the outcome of earlier attempts. Save the reply unedited.
5. **If it goes back.** Hand the review to Product, then repeat step 4. After two rejections, take the points of disagreement to the user, with both positions.
6. **Approval.** Show the user a short summary, a link to the document, the assumptions and the "For the user to decide" items. Wait for explicit approval. Silence or a new question is not approval.
7. **Record.** Update `status.md` and, if needed, `decisions.md`.

If the user asks for changes, the document goes back to Product and then through review again.

If an agent does not start or fails, tell the user and stop: do not take its place.

## 3. Close
Today the round stops at the approved spec, because the other roles do not exist yet. Say so clearly and leave the round open as "waiting for the Designer".

Also report: review attempts, blocking issues found, questions that reached the user and any rule proposals.
