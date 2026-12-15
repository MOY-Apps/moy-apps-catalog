# Find the weakest pages of a Confluence knowledge base

A knowledge base has hundreds of pages and one technical writer. Which five pages should be rewritten this month? Without data, the choice follows whoever complains loudest.

## Without an app

Confluence shows page views and, for signed-in users, reactions. Neither says that a page failed the reader. Atlassian's Jira Service Management portal has its own helpful vote for knowledge base articles, but only for articles read there ([Atlassian](https://support.atlassian.com/jira-service-management-cloud/docs/how-are-my-knowledge-base-articles-performing/)).

## With Feedback for Confluence

1. As a space admin, open **Space settings > Feedback Statistics**.
2. Click **Export Statistics to CSV** (top right). The file has page titles and IDs, total feedback, average rating and the date of the last feedback.
3. Open it in a spreadsheet and sort by average rating. Keep rows with at least five ratings.
4. For each of the five weakest pages, go back to the table and click **View Details**. Read the comments.
5. For the page where the comments say something clear, click **Export Page Details to CSV** and paste the lines into the ticket for the author.
6. Change one thing per page: title, first paragraph, a missing step.
7. Next month, open **View Details** again. The **By Page Version** chart shows whether the new version has a higher average.

| Average | Ratings | What to do |
| --- | --- | --- |
| Below 3 | Many | Fix this page first |
| Below 3 | One or two | Read the comments, then wait |
| Above 4 | Many | Use it as a model for other pages |
| Any | None | Check whether anyone finds the page |

## Tips

- The detail view has no date-range filter. For "last 30 days", export and filter in the spreadsheet.
- Statistics are per space. Repeat the export for each space you manage.
- Keep the CSV of each month. The app shows the current state, and old files show the trend.

## Read more

- [Feedback for Confluence: features and use cases](../apps/feedback-for-confluence.md)
- [Measure whether your documentation helps](confluence-page-feedback.md)

MOY Apps makes this app.
