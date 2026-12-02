# How to Change Who can Access Submissions After the Deadline

Two steps in your venue's [Workflow Timeline](../../getting-started/hosting-a-venue-on-openreview/navigating-your-venue-pages.md#workflow-timeline) decide who can read submissions after the deadline:

* **Submission Change Before Bidding** runs 30 minutes after the submission deadline. By default it gives all Senior Area Chairs, Area Chairs and Reviewers access to all submissions, so they can bid.
* **Submission Change Before Reviewing** runs 30 minutes after you deploy assignments. By default it limits access to each submission's assigned Senior Area Chairs, Area Chairs and Reviewers.

Each step replaces the readers of every active submission when it runs, so the step that ran last decides who can read your submissions. Withdrawn and desk-rejected submissions are not changed.

1. Go to the Workflow Timeline and find the step to edit. Use **Submission Change Before Reviewing** if you have deployed assignments, and **Submission Change Before Bidding** otherwise. The Workflow Timeline lists them as **Create Submission Change Before Reviewing** and **Create Submission Change Before Bidding**.
2. Click **Edit** next to **Readers** and select who can read submissions, as shown in the table below.
3. Click **Submit**.

| To release submissions to                        | Select                                                                                                                                                                                                        |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| All program committee members                    | **Program Chairs**, **All Senior Area Chairs**, **All Area Chairs**, **All Reviewers** and **Submission Authors**                                                                                             |
| Each submission's assigned committee members     | **Program Chairs**, **Assigned Senior Area Chairs**, **Assigned Area Chairs**, **Assigned Reviewers** and **Submission Authors**. These options are only available in **Submission Change Before Reviewing**. |
| Program Chairs and the submission's authors only | **Program Chairs** and **Submission Authors**                                                                                                                                                                 |
| Everyone                                         | **Public**                                                                                                                                                                                                    |

The Senior Area Chair and Area Chair options only appear if your venue has those roles. **Public** can't be combined with other options. If you don't select **Public**, you must select **Program Chairs** and **Submission Authors**.

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2Fs1Pa1Pvq1jnTb1cQ908N%2Fimage.png?alt=media&#x26;token=b276b7ce-bb9c-4aca-b62e-5fac4f365900" alt="The Create Submission Change Before Bidding step expanded in the Workflow Timeline, with the Readers editor open showing Program Chairs, All Senior Area Chairs, All Area Chairs, All Reviewers and Submission Authors selected, and the Public option in the dropdown."><figcaption><p>The Readers editor of Create Submission Change Before Bidding, as Program Chairs see it.</p></figcaption></figure>

You can change the readers as many times as needed.

{% hint style="info" %}
A step applies its readers on its **Activation Date**. After that date has passed, the step runs again each time you edit it, so your change reaches existing submissions right away. Before then, your change is applied when the step runs. To run the step now, click **Edit** next to **Dates** and set the **Activation Date** to the current time.
{% endhint %}

{% hint style="warning" %}
Edit only the step that ran last. If you edit **Submission Change Before Bidding** after **Submission Change Before Reviewing** has run, it runs again and gives all committee members access to every submission, replacing the assigned readers.
{% endhint %}

If you select **Public**, each submission also gets a publication date and a BibTeX entry. Fields hidden with **Restrict Field Visibility**, such as the author identities, stay hidden. See [How to Hide and Unhide Submission Fields from Reviewers](how-to-hide-and-unhide-submission-fields-from-reviewers.md).

These steps don't change submissions once a release step has updated them with their decision. To choose who can read submissions after decisions, see [How to make papers public after decisions are made](how-to-make-papers-public-after-decisions-are-made.md).
