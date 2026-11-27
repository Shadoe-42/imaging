# Workflow Checklist

Mise en place. Complete before any file operation. Five minutes, every time. Show the completed checklist to the creator and wait for approval.

1. **Context.** What was asked, in one sentence. Is it a close-ended question (answer it) or an action request (plan it)?
2. **Read.** The existing guide, the relevant manual pages, and any conflicting sources. Note the manual version.
3. **Scope.** Which files change, which are created, which are untouched. Anything outside the stated scope goes to the parking lot, not the work.
4. **Claims.** List the specific technical claims the change will introduce. Each needs a source tag or a warning flag.
5. **Conflicts and gaps.** Anything the manual does not state. Anything two sources disagree on. These become the test list.
6. **Estimate.** Number of operations. More than a handful needs a reason.
7. **Show and wait.** Present the plan. Execute only after approval.
8. **After.** Re-read the changed file against its sources. Check page numbers. Commit with a message that says what and why.

## Stop conditions

- A technical claim cannot be verified or flagged.
- The change touches files outside the approved scope.
- The creator's request conflicts with an earlier standard. Surface the conflict first.
