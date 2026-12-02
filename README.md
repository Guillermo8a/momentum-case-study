# Momentum · case study

A chief-of-staff app for students that works before you ask. Site: [momentumstudent.com](https://momentumstudent.com). The source is private.

![momentumstudent.com](img/momentum-site.png)

**The problem.** Students lose deadlines across Canvas, email and calendar, and planning the week takes time they don't have.

**What I built.** A phone app, a server and a landing page. It pulls in Canvas, email and calendar, writes a day brief and class briefs, and gives every deadline a start-by time. It began as my team's venture in Innovation (OIDD 6140). I wrote the code.

**How it works.** Expo (React Native) app → Fastify server → Postgres.

**Numbers** (source: git and the GitHub API, 1 Dec 2026)

- 153 commits, 30 Sep → 30 Nov 2026
- ~30k lines of code (tokei)

**Status.** Version 1 built in October 2026, with an Android build and an iOS simulator build, for a concierge test with 10 students.
