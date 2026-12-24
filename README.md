# Patrick Calhoun

I build web applications and study what happens when systems fail. My current project is a local infrastructure lab built with Python, FastAPI, React, and SQLite.

## What I’m working on

One bug taught me why a green health check can be misleading. The API was responding, but the dashboard was blank on Windows. The server was sending JavaScript as plain text, so the browser refused to run it. I added a regression test and extended the Docker smoke test to check the script the page actually loads.

Now I’m working on a related problem in telemetry. If a collector sends a reading and loses the response, how can it retry without counting the same reading twice?

## Selected projects

- **[Slanted Culture](https://github.com/Pat-Calh/slanted.culture)** — A web app built with Next.js, TypeScript, and Tailwind CSS.
- **[LocalLibrary](https://github.com/Pat-Calh/LocalLibrary)** — My implementation of MDN’s Express tutorial, where I practiced asynchronous database queries, form validation, and server-rendered views with Mongoose and Pug.
