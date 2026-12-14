# Hosting a Journal

Journals take submissions year-round instead of by a single deadline. Each submission is handled by an Action Editor and has its own review schedule. To set up a journal, submit a Journal Request instead of a Venue Request.

### Roles

**Editors-in-Chief (EICs):** Manage the journal, the Action Editors and the reviewer pool. EICs can also add certifications to accepted papers.

**Action Editors (AEs):** Manage individual submissions. The AE approves a submission for review, assigns reviewers and makes the decision.

**Reviewers:** Review submissions, take part in the discussion and submit an official recommendation. Set `expert_reviewers` to add an Expert Reviewers group.

**Authors:** Submit papers, recommend AEs, reply to reviews and upload the camera-ready version.

### Workflow

Every submission goes through the stages below. The length of each stage is set in weeks in the journal settings.

1. **AE recommendation:** Authors recommend AEs (`ae_recommendation_period`). Turn off with `skip_ac_recommendations`.
2. **Under review approval:** The AE decides whether the submission goes out for review (`under_review_approval_period`).
3. **Reviewer assignment:** The AE assigns reviewers (`reviewer_assignment_period`).
4. **Review:** Reviewers post their reviews (`review_period`).
5. **Discussion:** Authors, reviewers and the AE discuss the reviews (`discussion_period`).
6. **Official recommendation:** Reviewers post their recommendations (`recommendation_period`).
7. **Decision:** The AE posts the decision and any certifications (`decision_period`).
8. **Camera ready:** Authors upload the final version (`camera_ready_period`) and the AE checks it (`camera_ready_verification_period`). This stage is optional.

### Journal Request Fields

**Official Venue Name:** Full name of the journal, e.g. `International Journal of Computer Vision`.

**Abbreviated Venue Name:** Short name, e.g. `IJCV`.

**Contact Info:** Contact email for the journal.

**Support Role:** Email or profile ID of the person OpenReview should contact.

**Editors:** Emails or profile IDs of the Editors-in-Chief.

**Website:** URL of the journal's website.

**Settings:** Optional JSON to change the default settings. See [Customizing Settings and Forms for a Journal](https://docs.openreview.net/getting-started/hosting-a-venue-on-openreview/customizing-settings-and-forms-for-a-journal) for the full list.

### Steps

1. Go to the [OpenReview Support page](https://openreview.net/group?id=OpenReview.net/Support), click **OpenReview Support Journal Request**, fill in the fields and submit.
2. The requester gets an email confirming the request was received.
3. Support reviews the request, sets the venue ID and deploys the journal.
4. Open the journal group at its venue ID and check that the EICs have access.

### Tips

* The request can be edited until the journal is deployed
* Editing the request doesn't send a second confirmation email
* Each venue ID can only be used once
* Use the `*_additional_fields` settings to add fields to the submission, review, official recommendation and decision forms
* Default form fields are in `openreview/journal/invitation.py` in openreview-py
