## Functional Requirements
1. User account registration <br>
A user can use their Google Account to authenticate on the site <br>
2. User profile<br>
A user can edit their personal details using the profile page <br>
3. Profile verification <br>
A user can verify their account by submitting appropriate documentation <br>
4. Apply to the Job post <br>
A student can apply to a Job post on the Job board <br>
5. Job post moderation <br>
An admin can approve or reject a Job post created by a company <br>
6. Job post creation <br>
A company can create Job posts <br>
7. Job list filter <br>
A KU user can filter the Job board for Job posts <br>
8. Student Dashboard <br>
A Student can view their applied Job posts, Bookmarks and recent Job posts <br>
9. Company Dashboard <br>
A company can view their Job posts and applicants <br>
10. Email notification <br>
A student can be notified about their application status via Email <br>
11. Job bookmarking <br>
A student can bookmark interesting Job posts <br>

## Non-functional requirements
- The application will be portable and can be run on Windows, macOS, and Linux
- The application will be containerized with Docker for easy deployment
- Written with TypeScript and Python

## Site requirements
- The site should not freeze when encountering an error, and treat all errors with error handling
- All pages except those with limited visibility can be navigated from any page in the site
- The site will only allow authenticated users to use its features.

## Tech-stack
Frontend : Vue, Typescript, Tailwind CSS, vite <br>
Backend : Swagger, Flask, Python <br>
Database: MySQL <br>
IDE: Visual Studio Code <br>
Code Linter: Eslint, Ruff <br>
Code Formatter: Ruff, Prettier <br>

Reference: [KU-Seek SRS documentation](https://docs.google.com/document/d/1XC9J9rNeZg1j1wCw0Hof0KJQDLTcvWyA-OPj4Nf3wPY/edit?tab=t.0)