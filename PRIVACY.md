# Precedent privacy policy

_Last updated: December 20, 2026_

Precedent is a Forge app for Jira and Confluence. This policy explains what data it handles and where that data stays.

## Where your data lives

Precedent runs entirely on Atlassian Forge (Runs on Atlassian). It has no servers of its own and sends no data outside Atlassian: the app declares no external network access. Everything it stores is kept in Atlassian-hosted Forge storage for your site, under Atlassian's own security, hosting and data residency arrangements.

## What Precedent stores

For each installation, Precedent stores in Forge SQL:

- **Decisions:** the title, statement, rationale, status, dates and source page or work item of each decision, as written in your Confluence pages or recorded through the app, its Rovo agent or its MCP tools.
- **Decision owners:** the Atlassian account IDs of the people named on a Confluence decision.
- **Assumptions and links:** assumptions attached to decisions, and links to related pages, work items, teams, goals and pull requests.
- **Conflicts:** the Jira work item key, the reason it was flagged, and the account ID of the person who confirmed or dismissed it.
- **Sync state:** Confluence page IDs and version numbers, so missed page events can be caught up.

Precedent does not store names, email addresses or other profile details. Those are shown by Atlassian from the account ID at display time. Teamwork Graph details (teams, contributors, goals, pull requests) are fetched when you view them and are not kept.

## How data is used

Data is used only to provide Precedent's features: capturing decisions, checking Jira work against them, and answering questions from people and AI agents. It is not sold, shared with third parties, or used for advertising or training AI models.

## Who can see it

Every surface (issue panel, dashboard, Rovo agent, MCP tools) shows a decision only to people who can open its source Confluence page or Jira work item. Precedent's own access is limited to the scopes you approve at install time.

## Logs

Forge keeps operational logs for troubleshooting, which may include page IDs, page titles, work item keys and account IDs. These logs are held by Atlassian and visible only to the app developer.

## Retention and deletion

Data stays for as long as Precedent is installed. When you uninstall it, Atlassian deletes the app's stored data under the Forge platform's data retention policy. Example data can be removed from within the app at any time.

## Contact

Questions about this policy: open an issue at https://github.com/vanichitkara/precedent/issues, or use the support contact on the app's installation page.
