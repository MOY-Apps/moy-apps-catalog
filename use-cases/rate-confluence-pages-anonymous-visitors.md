# Let anonymous visitors rate your Confluence pages

Your product documentation lives in a public Confluence space. The readers have no account. You see page views, and nothing tells you which page failed. The Atlassian Community has many threads on this: "anonymous users can't like/react to a page", "Collecting anonymous feedback".

## Without an app

Reactions and comments in Confluence need a signed-in user. Atlassian lists reactions for anonymous users as a request in "Gathering Interest" ([CONFCLOUD-75749](https://jira.atlassian.com/browse/CONFCLOUD-75749)). The usual workaround is a link to an external survey. The answers then live outside Confluence and nobody knows which version of the page they were about.

## With Feedback for Confluence

1. Install the app on your Confluence Cloud site. The item **Feedback-for-Confluence** appears in the byline under the title of every page. It also works in the Confluence mobile interface.
2. A visitor without an account clicks the item, chooses one to five stars, optionally types a comment and clicks **Submit feedback**.
3. As a space admin, open **Space settings > Feedback Statistics**. Entries from visitors who are not signed in show as "Anonymous User".
4. Click **View Details** on a page to see the rating, the comment, the page version and the time of each entry.

Guest users (unlicensed) can rate pages as well, so partners who see only a few pages can answer without a licence and without comment rights.

## Tips

- "Anonymous" means "not signed in". If a signed-in user rates a page, space admins see the name.
- The comment is limited to 128 characters, so ask a short question: "What was missing?"
- A rating cannot be edited or deleted. One person can submit several, so look at the number of ratings next to the average.
- Add a line at the end of key pages, for example: "Did this page help? Click **Feedback-for-Confluence** under the title."
- Only space admins see the statistics, and only for their own space.

## Read more

- [Feedback for Confluence: features and use cases](../apps/feedback-for-confluence.md)
- [Measure whether your documentation helps](confluence-page-feedback.md)

MOY Apps makes this app.
