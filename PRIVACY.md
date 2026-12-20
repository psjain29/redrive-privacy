# Redrive privacy policy

Last updated: 20 December 2026

Redrive is a Forge app for Jira and Confluence. It works out what a blocked work item is waiting on and puts the work back in motion when that clears. This page says what data the app reads, what it keeps, and where that data lives.

## Where the app runs

Redrive runs entirely on Atlassian Forge. It has no servers of its own and its manifest declares no external network access, so it does not send your data to any system outside Atlassian.

## What the app reads

On sites where it is installed, and within the permissions an admin approved, Redrive reads:

- Jira work items: key, summary, description, status, labels, flag, links, assignee, and up to the 10 most recent comments.
- Confluence pages that a work item is waiting on: title, labels, owner and version.
- Teamwork Graph: page owners and work connected to a work item, read as the person viewing the panel.

## How the app uses a language model

To find what a blocked work item is waiting on, Redrive sends that work item's description, recent comments and links to the model hosted by Atlassian through Forge LLM. The request stays inside Atlassian. Redrive does not call any other AI service.

## What the app keeps

Redrive keeps its working data in Forge hosted storage, which belongs to your installation:

- One record per blocked work item: the work item key, what it is waiting on, a short quote from the comment or description that says so, and a confidence score.
- When a work item is waiting on a person: that person's Atlassian account ID and display name.
- The account ID of the person who blocked a work item, confirmed a move, accepted a suggestion, or saved the app's settings.
- A short event log per watched work item, and a history of work items Redrive has moved, which the space page shows.
- The app's settings for your site.

Redrive keeps no passwords, payment details or email addresses.

## How long data is kept

Records stay in Forge hosted storage while the app is installed. When the app is uninstalled, Atlassian removes the app's hosted storage for that installation.

## Sharing

Redrive does not sell data, show advertising, run analytics, or share data with third parties.

## Contact

Questions or requests about your data: psjain112@gmail.com
