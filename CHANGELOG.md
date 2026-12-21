# Changelog

## 0.1.4

- Expand npm search keywords for Claude, Cursor, and Windsurf.
- Link canonical homepage and Free Student MCP Suite docs at brightspacemcp.com.

## 0.1.3

- Update dependencies, including the MCP SDK (1.32.3), TypeScript 7.1 and Vitest 5.1.

- When find_older_edition finds no work, the error now names the three closest OpenStax titles and points to find_free_textbook.
- Requests to Open Library and DOAB now retry up to two times when the service answers with a rate limit or a server error, so a brief outage no longer ends in an error.
- Searches that include an author or publisher name, such as "Stewart Calculus", now match on the remaining words instead of ranking lower or dropping results.
- When find_free_textbook finds nothing, the reply now points to list_open_textbooks_by_subject and find_older_edition as next steps.
- lookup_isbn now adds a line and an openstax_alternative field when a free OpenStax textbook on the same topic matches the title.

## 0.1.2

- The built in OpenStax list now includes more titles, such as Principles of Finance, Entrepreneurship, Organizational Behavior, Human Resource Management, Principles of Marketing and several nursing books, so searches and subject lists find them.

## 0.1.1

- The first screen of the README now leads with the problem, a one line install and three example prompts for faster setup.
- The README now compares the server against course platform MCPs (Brightspace, Canvas, Moodle and Google Classroom), so a searcher can see that this server finds free textbook copies while those servers read a course platform account.

## 0.1.0

- First release. Open Textbook Finder MCP finds free legal textbooks from OpenStax, the Directory of Open Access Books (DOAB) and Open Library, with no API key and no account.
- Added `find_free_textbook`, which searches the three sources by title, ISBN or course topic. Open Library results are marked free for a public domain copy and borrow for a free loan.
- Added `lookup_isbn`, which tests the check digit, returns the edition details from Open Library and lists the other editions of the same book.
- Added `list_open_textbooks_by_subject`, which browses OpenStax and DOAB for a course topic.
- Added `find_older_edition`, which lists earlier editions of a textbook, closest to the current edition first.
- Every tool has an output schema and returns its results as fields next to the text answer.
- A source that is down no longer stops the others. The reply names the source that did not answer.
- Added tests for every tool that run against a fake network, plus tests that keep the README, llms.txt, glama.json and the package files in step with the code.
