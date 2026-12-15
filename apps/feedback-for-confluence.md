# Feedback for Confluence

Feedback for Confluence lets readers rate a page with one to five stars and leave a short comment. It also works for guests and for anonymous visitors of a public space, and shows whether a new version of the page is better than the old one.

| | |
| --- | --- |
| Works with | Confluence Cloud |
| Install | [Atlassian Marketplace](https://marketplace.atlassian.com/apps/2762813241) |
| Product page | [moy-apps.com](https://moy-apps.com/apps/feedback?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog) |
| User guide | [Documentation](https://moy-apps.atlassian.net/wiki/spaces/Info/pages/197558273) |

## Who it is for

- Software companies with public documentation in Confluence
- Internal IT, HR and support teams with a knowledge base
- Technical writers who want to know which page to fix first
- Organisations that share pages with guests or partners

## Problems it solves

- You see how often a page was opened, but not whether it helped.
- Anonymous readers cannot use Confluence reactions.
- You rewrote a page and do not know if it is better.

## What it does

- **Rating under the page title:** one to five stars and a comment of up to 128 characters.
- **For everyone:** users, guests and anonymous visitors.
- **Statistics per space:** number of ratings, average, and the same for the latest version.
- **Details per page:** every comment, with charts by version and by date.
- **CSV export** for the space and for a page.

## Use cases

### Collect feedback on public documentation

Install the app. The item **Feedback-for-Confluence** appears under the title of every page. A reader clicks it, picks one to five stars, writes a comment if wanted and clicks **Submit feedback**. Readers without an account can do this. You read the result in **Space settings > Feedback Statistics**, where such readers show as "Anonymous User". Details: [let anonymous visitors rate Confluence pages](../use-cases/rate-confluence-pages-anonymous-visitors.md).

### Hear from guests and partners

Guest users (unlicensed) can rate pages too, so external collaborators leave a rating without getting comment rights on the page. The entries appear in the same **View Details** list.

### Check whether a rewrite helped

Publish the new version of the page and wait for ratings. Open **Feedback Statistics**, click **View Details** for the page and compare the chart **By Page Version**. The columns for the last version show the count and the average of the newest version only. See [measure whether documentation helps](../use-cases/confluence-page-feedback.md).

### Decide which article to fix first

Click **Export Statistics to CSV**, sort by average rating and start with pages that have many ratings and a low average. A step-by-step routine: [review a knowledge base by rating](../use-cases/review-confluence-knowledge-base-by-rating.md).

### Read the comments of one page

Click **View Details** for a page and read every entry with user, text, rating, page version, date and time. **Export Page Details to CSV** gives the same list for a spreadsheet, for example to paste into a ticket for the author.

## Ready to use

**A text for the end of your pages**

> Did this page help? Click **Feedback-for-Confluence** under the title and tell us what is missing.

**How to read the numbers**

| Average | Ratings | What to do |
| --- | --- | --- |
| Below 3 | Many | Fix this page first |
| Below 3 | One or two | Read the comments, then wait |
| Above 4 | Many | Use it as a model for other pages |
| Any | None | Check whether anyone finds the page |

**Monthly review in 20 minutes**

1. Export the statistics of the space.
2. Pick the five weakest pages with at least five ratings.
3. Read the comments and change one thing per page.
4. Compare the ratings of the new version next month.

## When Confluence is enough

- All readers are logged in, and a thumbs-up is enough. Confluence has reactions.
- You want a discussion. Use page comments.
- Your articles are read in the Jira Service Management portal. It has its own "Was this helpful?" vote.

## FAQ

**Can anonymous visitors rate a page?**
Yes, if the space is public.

**Do I have to add a macro to every page?**
No. The rating appears on every page after the installation.

**Who sees the ratings?**
Space admins, in the space settings. Statistics are per space, so there is no view across spaces.

**Are ratings anonymous?**
Only for readers who are not signed in: they appear as "Anonymous User". For signed-in users, space admins see the name.

**Can a rating be edited or deleted?**
No. A reader can submit a new rating, so one person can appear more than once. Keep this in mind when you read an average.

**Can I filter by date?**
Not in the detail view, which can be sorted. Export to CSV and filter in a spreadsheet.

## Related guides

- [Measure whether documentation helps](../use-cases/confluence-page-feedback.md)
- [Let anonymous visitors rate Confluence pages](../use-cases/rate-confluence-pages-anonymous-visitors.md)
- [Review a knowledge base by rating](../use-cases/review-confluence-knowledge-base-by-rating.md)
- [Product page](https://moy-apps.com/apps/feedback?utm_source=github&utm_medium=referral&utm_campaign=moy-apps-catalog)

MOY Apps makes this app. Questions: [support portal](https://moy-apps.atlassian.net/servicedesk/customer/portal/2). Need something the app does not do? We also build [custom Atlassian apps](../services/custom-development.md). Atlassian, Jira and Confluence are trademarks of Atlassian.
