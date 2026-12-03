# How to Change the Expiration Date of the Submission Invitation

The submission form has two deadlines:

* The **due date** is the deadline shown to authors.
* The **expiration date** is when the form actually closes and authors can no longer submit.

In venues created with the Conference Review Workflow, the expiration date is always 30 minutes after the due date. This grace period lets authors finish submissions they started before the deadline. You do not set the expiration date yourself: change the due date and the expiration date follows it.

To change the submission deadline:

1. Go to your venue's [Workflow Timeline](../../getting-started/hosting-a-venue-on-openreview/navigating-your-venue-pages.md#workflow-timeline) and find the **Submission** step.
2. Click **Edit** next to **Dates**.
3. Set the **Due Date**, and the **Activation Date** if you also want to change when the form opens.
4. Click **Submit**. The form now closes 30 minutes after the new due date.

When the new expiration date is later than before, the steps that start when submissions close move back with it, so they do not open while authors can still submit. These include **Submission Change Before Bidding**, **Withdrawal**, **Desk Rejection** and the creation of the per-submission reviewer, area chair and senior area chair groups. Steps are never moved earlier, so if you shorten the deadline, check their dates in the Workflow Timeline.

{% hint style="info" %}
If your venue collects full submissions in a second phase, the submission form must close no later than the **Full Submission** step opens. Move the Full Submission dates first if the new deadline would be later.
{% endhint %}

{% hint style="warning" %}
Do not change the expiration date of the `<venue_id>/-/Submission` invitation directly with the Python client. An edit made that way skips the processing above, so steps that should wait for the deadline can start while the submission form is still open, and your expiration date is reset to 30 minutes after the due date the next time anyone saves the Submission dates.
{% endhint %}
