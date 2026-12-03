# What do the icons next to names and submissions mean?

OpenReview marks some names, authors, and items with small icons. Hover over an icon to see a short description. This page explains each icon and what, if anything, you need to do about it.

## Next to authors in the Author Console

The Author Console lists your submissions to a venue. Next to each author of a submission is an icon showing the state of that author's OpenReview profile:

| Icon                             | Tooltip                         | Meaning                                                                                                       |
| -------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Green circle with a check mark   | Profile is active               | The author has an active OpenReview profile.                                                                  |
| Red circle with an X             | Profile is not yet activated    | The author has an OpenReview profile but has not activated it yet.                                            |
| Gray circle with a question mark | Profile status is unknown       | The author was added by email address instead of by profile ID, so OpenReview does not look up their profile. |
| Gray circle with a minus sign    | Profile status is not available | The author was added by profile ID, but OpenReview could not find a profile with that ID.                     |

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2FwrLvoqVnF2CPTKqNwMre%2Fimage.png?alt=media&#x26;token=1af8112f-fcdc-41fc-9a27-825b994e87ef" alt="A submission in the Author Console. Alex Author and Jordan Lee have green check marks, Morgan Rivera has a red X, and Casey Kim has a gray question mark." width="336"><figcaption><p>A submission in the Author Console, as its authors see it.</p></figcaption></figure>

A question mark does not mean anything is wrong with the submission. To replace it with the author's profile status, edit the submission and replace the author's email address with their profile ID. If the author does not have a profile yet, ask them to [sign up](../creating-an-openreview-profile/signing-up-for-openreview.md) first. You can only edit the author list while the venue allows revisions; after that, see [How do I add/change an author of my submission after the deadline?](how-do-i-add-change-an-author-of-my-submission-after-the-deadline.md)

For a red X, ask the author to finish activating their profile. See [Resending an activation link](../creating-an-openreview-profile/resending-an-activation-link.md) and [Expediting profile activation](../creating-an-openreview-profile/expediting-profile-activation.md).

Venues can turn these icons off with the [`showAuthorProfileStatus`](../../reference/console-configuration/author-console.md) setting, so you may not see them in every Author Console.

## When adding authors to a submission

When you search for an author in a submission form, each result shows the person's profile ID, a status icon, and, when available, their email address:

* **Green circle with a check mark** (_Profile is active_): the person has an active profile.
* **Red circle with an X** (_Profile is not active_): the person has a profile but has not activated it. Ask them to activate their profile.

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2F6cMDATUFOl9pIbGlndu5%2Fimage.png?alt=media&#x26;token=7423b245-d19f-4076-b0af-5bf2bfa092c7" alt="Author search results in a submission form. ~Sam_Rivera1 has a green check mark and the masked email ****@example.edu; ~Morgan_Rivera1 has a red X."><figcaption><p>Author search results in a submission form.</p></figcaption></figure>

The email address is masked, for example `****@example.edu`. OpenReview hides the part of the address before the `@` from other users. A masked email is normal and has nothing to do with the red X.

## Next to items on a profile page

* **Circle with an "i"** (_Edited by_ followed by a group name): this name, email address, link, career entry, relation, or expertise entry was added or edited by someone other than the profile owner. The tooltip names who made the change.
* **Location pin**, next to an institution: hover over it to see the institution's city, state or province, and country.
* **Shield**, next to a relation (_Vouched relation_): the relation has been vouched for.
* **Eye**, next to a publication's venue (_Privately revealed to you_): the publication is not public, and you can see it because you are one of its readers, for example as an author.

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2FELSaLx9Xv1FvpyWyPMgl%2Fimage.png?alt=media&#x26;token=c9fadc4f-f8a7-495a-b7f4-492e12dc564e" alt="The Names section of a profile. The name Alexandra Author is followed by a gray circle with an"><figcaption><p>A name added by someone other than the profile owner.</p></figcaption></figure>

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2Fyei88qpcIzoqqw91Tk6V%2Fimage.png?alt=media&#x26;token=699d1a74-4106-4b86-a874-d42db4f6583f" alt="The Career &#x26; Education History section of a profile. Example University (example.edu) is followed by a location pin."><figcaption><p>An institution with location details.</p></figcaption></figure>

## On activity items

The [Activity](https://openreview.net/activity) page lists recent actions. Each item shows who can read it:

* **Globe** (_Readers: Everyone_): the item is public.
* **Person icon** (_Readers:_ followed by a list of groups): only the listed groups can read the item. When more than one group can read it, the icon is followed by **× N**, where N is the number of groups. Hover over the person icon to see them.

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2FntiAzINh9CIs0hUFkUGR%2Fimage.png?alt=media&#x26;token=3eb7dc66-108a-4cbe-9760-c15b1b727622" alt="An item on the Activity page. The heading row shows a person icon followed by × 5."><figcaption><p>An activity item that five groups can read.</p></figcaption></figure>
