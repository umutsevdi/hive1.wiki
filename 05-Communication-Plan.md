# Communication Plan

This document describes the project's progress tracking methodologies.

## Stakeholders

**Team** : [Umut Can Sevdi](https://github.com/umutsevdi), [Eylül Erdinç](https://github.com/eylul-commits), [Rumeysa Akgün İleri](https://github.com/rumeysaai) and [Selman Esat Doğan](https://github.com/Selman-Dogan)

**Customer** : [Suzan Üsküdarlı](https://github.com/uskudarli)

## Methodology

The project plan is organized into 12 weekly sprints. At the beginning of each 
sprint, a virtual meeting is scheduled to discuss progress, assign issues, and 
clarify project details. Meeting notes are recorded in the GitHub project page, 
and issues are managed through GitHub's project tracker.

Team members meet in person every Monday to collaborate on code implementation.

- An internal team messaging group is used as the primary channel for informal communication and quick updates.
- [GitHub](https://github.com/umutsevdi/hive1) serves as the central repository for source code management.
- [GitHub Projects](https://github.com/users/umutsevdi/projects/3) is used for sprint planning, issue tracking, and task assignment.
- [Excalidraw](https://excalidraw.com/) is used as a collaborative visual brainstorming and diagramming tool.

## Meeting Notes

Meeting notes are recorded at [GitHub Project Status Updates Panel](https://github.com/users/umutsevdi/projects/3/views/1?pane=info).

## Team Members

|Name|Primary Roles|
|--|--|
|Eylül Erdinç|Presentation, Product Owner, Front-end, Mobile|
|Umut Can Sevdi|Back-end, Project Management, CI/CD(DevOps), Maintenance|
|Rumeysa Akgün İleri|Software Design, UI/UX Design, Mobile, Front-end|
|Selman Esat Doğan|Testing, Documentation|



## RACI Matrix

R = Responsible (does the work), A = Accountable (owns outcome), C = Consulted, I = Informed.
|**Tasks**|Eylül Erdinç|Umut Can Sevdi|Rumeysa Akgün İleri|Selman Esat Doğan|
|--|--|--|--|--|
|Requirement Analysis|R|A|C|I|
|Back-end|A|R|C|I|
|Front-end|R|I|A|C|
|Mobile|A|I|R|C|
|UI/UX Design|A|I|R|C|
|CI/CD Deployment|C|R|A|I|
|Documentation|C|A|I|R|
|Project Plan|C|R|A|I|
|Testing|A|C|I|R|
|Presentation|R|I|A|C|

## Review & Approval
- Master and Development branches are protected from direct pushes.
- Every pull request has to be named after a GitHub issue.
- Every pull request expects an approved review from another team member.
- Every pull request automatically starts a GitHub workflow that runs the 
unit tests automatically. Pull requests without passing tests can not be merged.
- Pushes to master branch triggers a GitHub workflow that automatically generates
Docker images.
