# Fields

### **Structure of Profiles**

Profiles are an OpenReview object that contains properties. The main three properties that you can expect to interact with are:

**`id`**

* **Type:** `str`
* **Description:** The unique identifier of the profile, usually in the form `~First_Last1`.
* **Purpose:** Used as the unique reference to the user across OpenReview (e.g., for assigning roles, authorship, etc.).

`state`

* **Type**: `str`
* **Description**: The status of the profile
  * `Active` : Profile was moderated and is now active
  * `Active Institutional` : Profile contains an approved institutional email domain
  * `Inactive` : User has not completed Profile Registration (profile is not active)
  * `Rejected` : User needs to correct information in the profile and resubmit it for moderation
  * `Needs Moderation` : Profile is pending moderation

**`content`**

* **Type:** `dict`
* **Description:** The main body of the profile data. It contains structured information about the user.
* **Key Subfields:**
  * `names`: List of name entries. Each entry is a dict with keys like `first`, `last`.
  * `emailsConfirmed`: List of confirmed email addresses. Only returned to the profile owner and OpenReview staff.
  * `emails`: List of all email addresses. Only returned to the profile owner and OpenReview staff.
  * `preferredEmail`: The primary email to be used for communication. Only returned to the profile owner and OpenReview staff. Venues can get it as described in [How to get email addresses](../../../../how-to-guides/communication/how-to-get-email-addresses.md).
  * `history`: List of affiliations over time, each with `institution`, `position`, `start`, and `end`. An entry also has `verified: true` when the user has a confirmed institutional email that matches the institution. `verified` is read-only, is left out when the entry is not verified, and is only returned to logged-in users.
  * `homepage` , `gscholar`, `dblp`, `github`: Social and academic links.
  * `expertise`: Manually entered expertise areas.
  * `relations`: Manually entered relationships to other users in the OpenReview system.
