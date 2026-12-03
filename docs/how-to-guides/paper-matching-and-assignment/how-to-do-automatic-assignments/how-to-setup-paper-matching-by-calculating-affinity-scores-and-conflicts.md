# How to setup paper matching by calculating affinity scores and conflicts

### Setup Matching

Before you can run a matching for Senior Area Chairs, Area Chairs or Reviewers, OpenReview needs affinity scores and conflicts of interest for that committee. Once they are computed you can run the matching following the instructions [here](how-to-run-a-paper-matching.md).

In a venue created with the Conference Review Workflow, every committee has two steps for this in the [Workflow Timeline](../../../getting-started/hosting-a-venue-on-openreview/navigating-your-venue-pages.md#workflow-timeline):

* **\<Committee> Conflict**, for example **Reviewers Conflict**, creates `<your_venue_id>/Reviewers/-/Conflict` edges between committee members and the submissions they are in conflict with.
* **\<Committee> Affinity Score**, for example **Reviewers Affinity Score**, creates `<your_venue_id>/Reviewers/-/Affinity_Score` edges that represent each member's expertise for each submission.

Both steps run automatically at their activation date, which by default is three days after the submission deadline (the abstract deadline, if your venue has a separate full paper deadline, so that bidding can open before full papers are due). You can change it with the step's **Dates** editor, for example to compute conflicts and scores after the full paper deadline instead.

{% hint style="warning" %}
Neither step runs until you configure it. Before the activation date, expand each step in the Workflow Timeline and:

* In **Reviewers Conflict**, open **Policy** and select a conflict policy and the number of years of profile history to consider (enter 0 to use all of it). The policies are described [below](how-to-setup-paper-matching-by-calculating-affinity-scores-and-conflicts.md#conflict-detection-policy).
* In **Reviewers Affinity Score**, open **Model** and select the model that will compute the scores.

If a step reaches its activation date without a policy or model, it records "Conflicts were not computed: no conflict policy was selected" or "Affinity scores were not computed: no affinity score model was selected" in its log and does nothing.
{% endhint %}

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2FoabUA1BUjkwpswrJ926b%2Fimage.png?alt=media&#x26;token=5f088dc2-4160-4839-8e43-4f2f9cdd4fe9" alt="The Policy editor of the Reviewers Conflict step, with Default selected as the conflict policy, 5 entered as the number of years, and Submit and Cancel buttons."><figcaption><p>The Policy editor of the Reviewers Conflict step in the Workflow Timeline.</p></figcaption></figure>

Saving a new policy or model after the activation date has passed runs the step again a few seconds later, so you can also use it to recompute conflicts or scores, for example after more reviewers have joined. Repeat the configuration for every committee you will match: Reviewers, Area Chairs and Senior Area Chairs, or whatever your venue calls them.

{% hint style="danger" %}
Calculating affinity scores can be a lengthy process depending on the size of your venue. Wait for one computation to finish before starting another.
{% endhint %}

{% hint style="warning" %}
It is important that all Senior Area Chairs, Area Chairs, and Reviewers have a complete and updated Profile including their publications. Users can [import publications from DBLP](../../../getting-started/creating-an-openreview-profile/importing-papers-from-dblp.md) by editing their Profile. This will improve the quality of the affinity scores and conflicts.
{% endhint %}

#### Senior Area Chairs

In venues created with the Conference Review Workflow, Senior Area Chairs are assigned to Area Chairs, and they oversee the submissions assigned to their Area Chairs. For this reason the **Senior Area Chairs Affinity Score** step computes scores between Senior Area Chairs and Area Chairs instead of submissions, and there is no Senior Area Chairs Conflict step.

When Area Chair conflicts are computed, the conflicts of each Area Chair's assigned Senior Area Chair are added to that Area Chair's conflicts. This guarantees that there are no conflicts between a submission and its assigned Area Chair and Senior Area Chair.

#### Area Chairs

{% hint style="warning" %}
If your venue has Senior Area Chairs, **deploy the Senior Area Chair assignments before computing Area Chair conflicts**. Otherwise the Senior Area Chair conflicts are not transferred to the Area Chairs. If you computed them too early, save the **Area Chairs Conflict** policy again after deploying to recompute them.
{% endhint %}

The **Area Chairs Conflict** and **Area Chairs Affinity Score** steps compute conflicts and affinity scores between Area Chairs and submissions.

#### Reviewers

The **Reviewers Conflict** and **Reviewers Affinity Score** steps compute conflicts and affinity scores between Reviewers and submissions.

### Conflict Detection Policy

Conflict detection uses the users' Profiles and their publications in OpenReview, as long as the publications are publicly visible. Therefore, the more complete and accurate the information in the Profile is, the better the conflict detection.

The sections of the Profile used for conflict detection are the _Education & Career History_ section and the _Advisors, Relations & Conflicts_ section. The emails listed in a Profile are not used. A committee member who does not have a Profile yet, and is therefore identified by an email address, is matched by the domain of that address.

Another parameter that can be controlled is the number of years you want to consider when looking at conflicts. For example, there might be two users who worked at Company C at some point. However, User A worked at Company C ten years ago and User B just started working at Company C. If the number of years is set to 5, a conflict won't be detected between User A and User B because only the history, relations and publications from the past 5 years will be taken into consideration. **If you enter 0, all relations, history, and publications are taken into consideration for conflict detection.**

There are three policies when computing conflicts: **Default**, **NeurIPS** and **Comprehensive**. You can also select **I will upload my own conflicts** and [post the conflict edges yourself](../how-to-post-a-custom-conflict.md), for example after [creating your own conflict policy](../how-to-create-your-own-conflict-policy.md).

#### Default Information Extraction Policy

1. Uses the domains, and computes their parent domains, from every entry of the _Education & Career History_ section.
2. Uses every relation listed in the _Advisors, Relations & Conflicts_ section.
3. Uses the publication ids in OpenReview that the user authored.

#### NeurIPS Information Extraction Policy

1. Uses the domains, and computes their parent domains, from the _Education & Career History_ section. Positions that contain the word "intern" are ignored.
2. Uses the relations listed in the _Advisors, Relations & Conflicts_ section. The number of years only limits Coauthor and Coworker relations; all other relations are always used.
3. Uses the publication ids in OpenReview that the user authored.

#### Comprehensive Information Extraction Policy

The same as the NeurIPS policy, except that internships in the _Education & Career History_ section are included.

### Conflict Detection

Depending on the number of years you selected, part or all the Profile information will be considered when computing conflicts. For example, if you use the value 5, only the most recent 5 years of the Profile's data will be used to compute conflicts.

Once all the information is extracted from the users' Profiles, the following rules apply to find a conflict between a committee member and the authors of a submission:

* If any of the domains/parent domains from the member's _Education & Career History_ matches one from an author's, then a conflict is detected.
* If the member lists an author in their _Advisors, Relations & Conflicts_ section, or an author lists the member in theirs, then a conflict is detected.
* If the member and an author share a publication, in other words, if they are coauthors, then a conflict is detected.
* If the member is one of the authors, then a conflict is detected.

**Ignored domains:** Conflict computation skips common email provider domains (`gmail.com`, `googlemail.com`, `outlook.com`, `hotmail.com`, `live.com`, `msn.com`, `yahoo.com`, `ymail.com`, `aol.com`, `qq.com`, `126.com`, `163.com`, `foxmail.com`) and the independent-researcher domain `independent-researcher.org`. Two profiles sharing only one of these domains are **not** treated as conflicting.

### Compute Affinity Scores

OpenReview has different models available to compute affinity scores between users and submissions. You can select them in the **Model** editor of the Affinity Score step:

* specter2+scincl (we find that this model has the best performance)
* specter2
* scincl
* specter+mfr

If you want to learn more about the models, you can find the open source repository [here](https://github.com/openreview/openreview-expertise).

You can also use your own affinity scores. Select **I will upload my own affinity scores**, and then either:

* enter the job ID of an [Expertise API job you ran yourself](../how-to-compute-affinity-scores.md) in the expertise job ID field, and the step will post its scores once the job has completed, or
* leave the job ID empty and [post the affinity score edges](../how-to-upload-edges-in-bulk.md) to `<your_venue_id>/Reviewers/-/Affinity_Score` yourself.

### Troubleshoot Paper Matching

Each step reports its result in its log, which you can see under the step in the Workflow Timeline. If some committee members do not have a profile, the log lists them, for example 'Affinity scores were successfully computed. The following Reviewers do not have a profile: …'. This message does not mean that the process failed, but that those members were excluded from the calculations. You have two options:

1. Remove the members without profiles from the committee group.
2. Remind them that they need OpenReview profiles and wait for them to create them. Then save the step's **Policy** or **Model** again to recompute.

The step also does nothing, and says so in its log, if the committee group has no members or the venue has no submissions yet.

You can confirm that the affinity scores were computed by checking that edges exist for the score invitation: `https://api2.openreview.net/edges?invitation=<your_venue_id>/Reviewers/-/Affinity_Score`. Next, you should be able to run a paper matching from the **Reviewers Paper Assignment** link in your Program Chairs console.
