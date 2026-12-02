# Exercise: The Submission Invitation

Authors submit to your venue through its **Submission invitation**, `<YOUR_VENUE_ID>/-/Submission`, which is created when the venue is deployed. Workflow chairs change it through three edit invitations rather than editing it directly. This exercise walks through reading the invitation and making each kind of change.

## How the Submission invitation works

* **Who can submit:** any user with an OpenReview profile. Authors must complete a human verification check to submit.
* **When:** the form opens at the activation date and closes at the due date shown to authors. It stays open for 30 more minutes after the due date, so authors can finish submissions they started before the deadline.
* **What it creates:** each submission is a note with its own submission number. By default it is visible only to the venue and the submission's authors, and the authors can edit it until the form closes.
* **Notifications:** by default, the submission's authors receive an email when a submission is posted, updated or deleted.

In the Workflow Timeline, the **Submission** step has three edits, each backed by its own invitation:

| Edit              | Invitation                                   | What it changes                                                                                           |
| ----------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Form Fields**   | `<YOUR_VENUE_ID>/-/Submission/Form_Fields`   | Add, modify or remove form fields, and choose the licenses authors can pick.                              |
| **Dates**         | `<YOUR_VENUE_ID>/-/Submission/Dates`         | The activation date and due date. The form closes 30 minutes after the due date.                          |
| **Notifications** | `<YOUR_VENUE_ID>/-/Submission/Notifications` | Whether Program Chairs and/or the submission's authors are notified, and the email template they receive. |

#### Related guides

* [Default Submission Form](../../reference/default-forms/default-submission-form.md): the fields a new venue starts with
* [Customizing your submission form](../../getting-started/hosting-a-venue-on-openreview/customizing-your-submission-form/)
* [Changing your submission deadline](../../getting-started/hosting-a-venue-on-openreview/changing-your-submission-deadline.md)
* [How to remove the Abstract Registration Deadline](../../how-to-guides/workflow/how-to-remove-the-abstract-registration-deadline.md)
* [How to make submissions available before the submission deadline](../../how-to-guides/workflow/how-to-make-submissions-available-before-the-submission-deadline.md)
* [How to begin the Review Stage while submissions are open](../../how-to-guides/workflow/how-to-begin-the-review-stage-while-submissions-are-open.md)

#### Objectives

Learn to use the OpenReview API to:

1. Read the Submission invitation's dates and form fields
2. Find the edit invitations of the Submission step
3. Change the submission deadline
4. Add and remove a form field
5. Change who is notified about new submissions
6. Check who can read a submission

**Setup:** Complete [Prerequisites](prerequisites.md). Do this exercise before your venue's submission deadline, on a dev venue that has no real submissions. Ensure that you have instantiated the API client in a variable `client` and set `venue_id` before beginning.

#### 1. Read the Submission Invitation

**Task**: Retrieve the Submission invitation and print its activation date, due date and expiration date, and the names of its form fields.

**Hints**:

* Read [**Introduction to Invitations**](../../getting-started/objects-in-openreview/introductions-to-invitations.md). The dates are `cdate`, `duedate` and `expdate`, in milliseconds since the epoch.
* The form fields are the keys of `edit['note']['content']`.

```python
import datetime

submission = client.get_invitation(f'{venue_id}/-/Submission')
print(datetime.datetime.fromtimestamp(submission.cdate / 1000))
print(datetime.datetime.fromtimestamp(submission.duedate / 1000))
print(datetime.datetime.fromtimestamp(submission.expdate / 1000))
print(list(submission.edit['note']['content'].keys()))
```

**Check your work:**\
The due date matches the submission deadline in your venue's Workflow Timeline, and the expiration date is 30 minutes later. The fields are those of the [Default Submission Form](../../reference/default-forms/default-submission-form.md), the `email_sharing` and `data_release` agreements authors confirm, and the `venue` and `venueid` fields that OpenReview fills in.

#### 2. Find the Edit Invitations

**Task**: List the invitations whose IDs start with `<YOUR_VENUE_ID>/-/Submission/`.

**Hints**:

* `get_all_invitations` takes a `prefix` parameter.

```python
for invitation in client.get_all_invitations(prefix=f'{venue_id}/-/Submission/'):
    print(invitation.id)
```

**Check your work:**\
The output lists the `Dates`, `Form_Fields` and `Notifications` invitations from the table above.

#### 3. Change the Submission Deadline

**Task**: Move the submission deadline one day earlier by posting an edit to the Dates invitation.

**Hints**:

* See [**Changing your submission deadline**](../../getting-started/hosting-a-venue-on-openreview/changing-your-submission-deadline.md) for the same change in the Workflow Timeline.
* The Dates invitation takes both an `activation_date` and a `due_date`, in milliseconds. Pass the current activation date to keep it unchanged.

```python
one_day = 24 * 60 * 60 * 1000

client.post_invitation_edit(
    invitations=f'{venue_id}/-/Submission/Dates',
    content={
        'activation_date': {'value': submission.cdate},
        'due_date': {'value': submission.duedate - one_day}
    }
)
```

{% hint style="info" %}
If your venue has a full submission deadline, the submission form must close before the **Full Submission** step opens. A later due date is rejected with "Submission expiration date must be less than or equal to the Full Submission activation date", so move the Full Submission dates first.
{% endhint %}

**Check your work:**\
Wait a few seconds for the change to be processed, then repeat step 1. The due date is one day earlier and the expiration date is still 30 minutes after it.

#### 4. Add and Remove a Form Field

**Task**: Add an optional `code_url` field to the submission form, check that it is there, then remove it.

**Hints**:

* See [**Customizing your submission form**](../../getting-started/hosting-a-venue-on-openreview/customizing-your-submission-form/). The Form Fields invitation adds or replaces the fields you send and keeps the rest; send `{'delete': True}` for a field to remove it.
* Every Form Fields edit must also set the licenses authors can choose. Send the current ones to keep them unchanged.

```python
client.post_invitation_edit(
    invitations=f'{venue_id}/-/Submission/Form_Fields',
    content={
        'content': {
            'value': {
                'code_url': {
                    'order': 20,
                    'description': 'Optional link to the code for this submission.',
                    'value': {
                        'param': {
                            'type': 'string',
                            'regex': r'^https?://.+',
                            'optional': True
                        }
                    }
                }
            }
        },
        'license': {
            'value': submission.edit['note']['license']['param']['enum']
        }
    }
)
```

To remove the field, post the same edit with `'code_url': {'delete': True}` as the only field.

**Check your work:**\
After adding it, `'code_url' in client.get_invitation(f'{venue_id}/-/Submission').edit['note']['content']` is `True`, and the field appears in the submission form on your venue page. After removing it, the same check is `False`.

#### 5. Change Who Is Notified

**Task**: Notify the Program Chairs, as well as the authors, whenever a submission is posted.

**Hints**:

* The Notifications invitation takes the list of groups to notify and the email template. Send the current template to keep it unchanged.
* See [**How to customize emails sent through OpenReview**](../../how-to-guides/communication/how-to-customize-emails-sent-through-openreview.md) for the tags you can use in the template.

```python
client.post_invitation_edit(
    invitations=f'{venue_id}/-/Submission/Notifications',
    content={
        'users_to_notify': {'value': ['submission_authors', 'program_chairs']},
        'submission_email_template': {'value': submission.content['submission_email_template']['value']}
    }
)
```

**Check your work:**\
`client.get_invitation(f'{venue_id}/-/Submission').content['users_to_notify']['value']` is `['submission_authors', 'program_chairs']`.

#### 6. Check Who Can Read a Submission

**Task**: Post a test submission and print its readers.

**Hints**:

* Post the submission as in [**Exercise: Understanding Notes**](exercise-understanding-notes.md), step 1.

```python
note = client.get_notes(invitation=f'{venue_id}/-/Submission')[0]
print(note.number, note.readers)
```

**Check your work:**\
Before the deadline, the readers are your venue ID and the authors' profile IDs. Reviewers and Area Chairs get access later, when the **Submission Change Before Bidding** step runs; see [How to make submissions available before the submission deadline](../../how-to-guides/workflow/how-to-make-submissions-available-before-the-submission-deadline.md).
