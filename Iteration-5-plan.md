# Iteration 5 plans

## Goals
The goal of the fifth iteration of KU-Seek aims to complete left over tasks from the forth iteration, create profile pages for student and staff, write handlers to secure and verify authorization, and migrate the database queries to an ORM library

## Milestones
1. All tasks from Iteration 4 are complete and closed in the project tracker.
1. A student dashboard and company dashboard is created.
1. Wrappers that handle authorization and authentication for APIs is created.
1. The database uses sqlalchemy ORM and albemic for migrations, syncronizing development databases

## Features
1. Profile pages for students and staff

## Acceptance criteria
1. All profile pages can be updated
1. APIs deny access when the user does not have matching credentials
1. APIs must return the appropriate http code when denying access due to credentials
1. The database is updated when the ORM is called.
1. The ORM must have transactions setup.