# Reporting a security problem

Jobtonomy is in a beta for invited testers. This page says how to report a security problem in it.

## How to report

Write to `jobtonomy@gmail.com`.

- Say what you did, what happened, and which version of the app you used. Settings, under About, shows the version.
- Leave out private data, yours and other people's. Never send a password, an AI key, or an invitation code.
- Tell us before you tell others, so that we can fix it first.

Do not use the app's feedback form for a security problem.

## What to expect

- We answer within 5 working days. A working day is Monday to Friday, but not a US federal holiday.
- An answer is not a fix.
- We pay no reward.

## What is in scope

- The app itself: its pages, its files in the data folder, what it sends, and its installer and updates.
- The public releases repository, and the files published there.
- The maker's own script that receives usage counts.

Not in scope: a company's application form, a job board, an AI provider, GitHub's and Google's own services, or the Microsoft Edge or Google Chrome the app opens. Report those to their makers.

## What the app is built to protect

In the app, Help says it in plain words: "Privacy and security", "What is sent where", and "About the beta".

The app's code is in a private repository. There, `docs/security_model.md` says what the app protects, from whom, and by which control and test, and `docs/security_overview.md` is its short form.
