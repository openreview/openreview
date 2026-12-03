# How to support different tracks for a venue

A Conference Review Workflow venue can have tracks. All tracks follow the same workflow, with the same deadlines and the same forms, but each track can have its own reviewers, area chairs, and senior area chairs, who are matched only to the submissions in their track. If your tracks need different deadlines or different review forms, submit a separate Conference Review Workflow request for each track.

## Setting up tracks

1. **Name one committee role per track in your venue request.** In the Conference Review Workflow request form, list a reviewer role for each track under **Reviewer Groups Names**, for example `Reviewers`, `Security_Reviewers`, `Systems_Reviewers`. Do the same under **Area Chair Groups Names** and **Senior Area Chair Groups Names** if your venue has area chairs and senior area chairs. Each name becomes its own group, with its own recruitment and its own matching. List the area chair roles in the same order as the reviewer roles they work with: the area chairs of a role reassign reviewers from the reviewer role in the same position.
2.  **Add a `track` field to your submission form.** In the Workflow Timeline, open the **Submission** step and edit its fields (see [Customizing your submission form](../../getting-started/hosting-a-venue-on-openreview/customizing-your-submission-form/)). The field must be named `track` and have a list of options, one per track:

    ```json
    {
      "track": {
        "order": 8,
        "description": "Select the track your submission belongs to.",
        "value": {
          "param": {
            "type": "string",
            "enum": [
              { "value": "Security", "description": "Security and Privacy" },
              { "value": "Systems", "description": "Systems and Infrastructure" }
            ],
            "input": "select"
          }
        }
      }
    }
    ```

    Authors see the `description` of each option; the submission stores its `value`.
3. **Assign each per-track group to its track.** Saving a `track` field gives every reviewer, area chair, and senior area chair group a **Track** option in the Workflow Groups section of the Workflow Timeline. Set it on each per-track group, for example `Security` on `Security_Reviewers`. From then on, that group's affinity scores, conflicts, proposed assignments, and assignment configuration only consider submissions in its track. Leave the track empty on a group that should consider every submission.
4. **Recruit and match each role.** Program Chairs recruit each track role and run [paper matching](../paper-matching-and-assignment/) for each role separately.

Area chairs can [reassign reviewers](../paper-matching-and-assignment/how-to-enable-reviewer-reassignment-for-area-chairs.md) within their track once you enable it for their group.

If the needs for your venue are not addressed here regarding tracks, please [Contact Support](https://openreview.net/contact). We can try to accommodate custom requests, however, we need to know at least one month before submissions open.
