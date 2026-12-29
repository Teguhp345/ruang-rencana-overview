# Working with AI

I built this product with Claude. These are the parts of the process that made the biggest difference.

## 1. One brief for every chat

A single document holds the product scope, stack, code rules, data model and business rules. Every new chat starts from it. See the [shortened version](project-rules.md).

## 2. Numbered decisions

Every technical or product choice gets an ID, a reason and a status: accepted, proposed or superseded. The AI does not reopen accepted decisions. When a choice changes, the old entry stays and points to the new one.

## 3. Small, complete phases

| Phase | Result |
|---|---|
| 0 | Repository structure, code standards, API response format |
| 1 | Database schema, authentication, shared workspace |
| 2 | Design system, login pages, route protection |
| 3 | Budget, expenses and savings |
| 4 | CMS: guests, rundown, message templates |
| 5 | Digital invitations and RSVP |
| 6 | WhatsApp sending and calendar sync |
| Deploy | Staging, production and CI/CD |

Each phase delivers only the changed files, with tests where they apply and one commit message.

## 4. Verified and not verified

Each phase ends with two lists: what was tested, and what was not. A feature that passed with faked API responses is not reported as working with the real service. The second list becomes my manual test plan.

## 5. What stays with me

I decide the product behaviour, confirm proposed decisions, install packages, run the commands, test the result and handle every commit.
