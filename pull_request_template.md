<!--
PR title convention: (TICKET-NUMBER) - Ticket title
e.g (EXP-123) - Adjust user permissions policy

Linear/Jira will autolink based on the title. Do NOT duplicate ticket details. This template is for the technical perspective.

Every section is required. Use "N/A" with a reason if a section does not apply.
-->

## Ticket
<!-- Link to the ticket -->

## Related PRs
<!-- 
- Depends on: #123
- Part of stack: #120, #121, #122
- Follow-up to: #100
Use "N/A" if none.
-->

## Summary & Implementation
<!--
1-3 sentences on what this PR does technically and why this approach.

Then list the 2-5 conceptual changes a reviewer should look at, in review order:
- Added `UserPermissionsPolicy`
- Refactored `UsersController#update` to delegate to it
- Updated `users_controller_test.rb` for the new branches

Optionally, add screenshots or preview video for a full feature PR
-->


## Out of scope
<!--
Anything intentionally deferred (link to new ticket if available).
Open questions for the reviewer to consider.
-->

## Author checklist
- [ ] I have personally run and tested these changes (not only an AI agent)
- [ ] I have ensured relevant .env.example, README.md or CHANGELOG.md files are updated

## Project checklist
<!-- Project-specific items, if any, live in the repo's own template -->
