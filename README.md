![Podcast Hosting: A podcaster's download totals and a chart of downloads per day, above the list of their shows and episodes.](.github/podcast-hosting.png)

# Podcast Hosting

An open source podcast hosting app for podcasters, with shows and episodes, audio and cover uploads, an RSS feed for every show and a dashboard of downloads. Use the podcast hosting app as it is, or ask an AI agent such as Claude Code for each change your podcast needs.

**[Run the podcast hosting app on your machine](https://elements.dev/apps/podcast-hosting)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Shows.** A podcaster creates a show with a title, description, category and cover art. Each show gets a public page with its episode list.
- **Episodes.** Upload an audio file for each episode and write its show notes in markdown. The episode page has a player and the rendered notes.
- **RSS feed.** Every show has an RSS feed that Apple Podcasts, Overcast, Pocket Casts and other podcast apps subscribe to. The show page has a button that copies the feed address.
- **Scheduled episodes.** Publish an episode now, or pick a date and time. The episode stays off the public page and the feed until then.
- **Download counts.** Each download of an episode's audio is counted. The dashboard shows downloads today, over seven days and over thirty days, with a chart per day.
- **Podcaster accounts.** A person signs up, signs in and manages only their own shows and episodes.

## Elements

You continue building the podcast hosting app with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This podcast hosting app is built with these parts of Elements:

- **Live tables.** The dashboard totals and the download chart change on the podcaster's open dashboard as downloads arrive.
- **Sign-in and sessions.** Podcaster accounts, and the check that each person edits only their own shows.
- **File uploads.** Cover images and episode audio are uploaded with the show and episode forms.
- **RPC functions.** The browser calls server functions directly to save shows and episodes.
- **Migrations.** SQL files define the tables and the sample shows, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
