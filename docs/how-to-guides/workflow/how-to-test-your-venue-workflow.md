# How to test your venue workflow

See also:

* [Post a test submission](how-to-create-change-and-delete-notes.md#quickstart-posting-a-submission-with-python)
* [Post, edit, and delete test reviews](how-to-create-change-and-delete-notes.md#quickstart-posting-editing-and-deleting-a-test-review)

If you wish to test your venue workflow, please use the dev site, as testing on your live venue page can cause collisions and issues when you run your workflow live. To do so, go to [dev.openreview.net](https://dev.openreview.net/) and complete the following steps:

1. Create a profile for yourself on the dev site.
2. Go to the [Host a Venue page on the dev site](https://dev.openreview.net/group?id=OpenReview.net/Support) and submit the **Conference Review Workflow** request form, filled in the way you plan to fill it in for your real venue. See [Request a Venue](../../conference-review-workflow/new-venue-ui-beta.md) for the fields. The submission deadline must be in the future, or the form is rejected.
3. Contact us through the contact form with a link to your dev request so that we can deploy the venue for you. Only the OpenReview team can deploy a request.
4. Once the venue is deployed, open your Program Chairs console and follow its **Workflow Configuration** link to the Workflow Timeline. Configure and run the workflow steps there as you would for your real venue; the [Example Workflow](../../conference-review-workflow/new-venue-ui-beta.md) walks through them.

To script against your dev venue with the [Python client](../../getting-started/using-the-api/installing-and-instantiating-the-python-client.md), use `baseurl='https://api2.dev.openreview.net'` and your dev profile credentials.

#### Notes about the dev site

* The **dev site uses a separate database** from the live site- this means that no information is shared between the two sites.
* **Emails are disabled** on the dev site, except for **signup confirmation links**. This means that your test emails will not actually be sent, but they will show up in the messages tab of the site.
* If you want to test with **real author names**, you must **create those profiles on the dev site**. Some profiles may already exist from previous testing.

### Resetting the Venue

Workflow steps run on the dates set in the Workflow Timeline, so most steps can be re-run by changing their dates to reopen them. If you want to reset to the beginning of the review step:

1. [Delete the test reviews](how-to-create-change-and-delete-notes.md#quickstart-posting-editing-and-deleting-a-test-review) from the venue
2. [Undeploy the assignments](../paper-matching-and-assignment/how-to-undo-deployed-assignments.md) on the assignments page
3. [Re-assign](../paper-matching-and-assignment/) reviewers as necessary
4. Change the dates of the **Official Review** step in the Workflow Timeline to reopen it
