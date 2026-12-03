# How to create, change, and delete notes

Jump to:

* [Quickstart: posting a test submission](how-to-create-change-and-delete-notes.md#id-1.-posting-creating-a-note)
* [Quickstart: automatically posting desk rejections](how-to-create-change-and-delete-notes.md#quickstart-posting-a-desk-rejection-for-submissions-missing-pdfs)
* [Quickstart: changing readers](how-to-create-change-and-delete-notes.md#quickstart-update-the-readers-of-a-note)
* [Quickstart: posting and deleting test reviews](how-to-create-change-and-delete-notes.md#quickstart-posting-editing-and-deleting-a-test-review)
* [Quickstart: deleting fields](how-to-create-change-and-delete-notes.md#id-3.-deleting-notes-and-fields)

## 1. Posting (Creating) a Note

To **post a new Note**, create a `Note` object with required fields, then use `client_v2.post_note_edit()`.

#### Required fields include:

* `invitation`: the invitation ID defining the note type (e.g., a submission, review, comment)
* `forum`: the ID of the main submission this note belongs to (for replies)
* `signatures`: who is posting (usually a profile ID)
* `readers`: who can read this note
* `writers`: who can modify the note
* `content`: a dictionary of the note content fields (title, authors, review text, etc.)

### Quickstart: Posting a submission with Python

Posting a submission with Python is typically reserved for testing venue workflows and changes.

{% hint style="info" %}
PCs and Reviewers that are also authors of test submissions will be conflicted later on in the process. We recommend using test author profiles for the submission process.
{% endhint %}

```python
#create the submission note
venue_id = test_venue_id
author_ids = [ "~Author_One1"]
your_id = "~PC_ID1"
i = 1
test_pdf_path = './data/paper.pdf'
note = openreview.api.Note(
        license = 'CC BY-SA 4.0',
        content = {
            'title': { 'value': 'Paper title ' + str(i) },
            'abstract': { 'value': 'This is an abstract ' + str(i) },
            'authorids': { 'value': author_ids_or_emails },
            'authors': { 'value': author_ids_or_emails},
            'keywords': { 'value': ['machine learning', 'nlp'] },
            'pdf': {'value': '/pdf/' + 'p' * 40 +'.pdf' },
        }
    )
#url = client.put_attachment(test_pdf_path, f'{venue_id}/-/Submission', 'pdf')
#note.content['pdf'] = url

#post the note
note = openreview_client.post_note_edit(
    invitation=f"{venue_id}/-/Submission",
    signatures=[your_id],
    readers=[venue_id] + author_ids,
    writers = [venue_id] + author_ids,
    note=note
)
```

### Quickstart: Posting a desk rejection for submissions missing PDFs

PCs may want to programmatically desk-reject submissions that are missing PDF files once the submission deadline has passed. You can use the script below to do so.

```python
venue_id = "<VENUE_ID>"

submissions = client.get_all_notes(invitation=f'{venue_id}/-/Submission')
#gets the desk rejection name of the invitation
desk_rejection_name = client.get_group(venue_id).content['desk_rejection_name']['value']
    
# for each submission note that does not contain a pdf field, post a desk rejection note
for submission in submissions:
    #Check for a pdf field value
    if not submission.content.get('pdf', {}).get('value'): 
        desk_reject_note = client.post_note_edit(
                    #desk rejection invitation
                    invitation=f'{venue_id}/Submission{submission.number}/-/{desk_rejection_name}',
                    signatures=[f'{venue_id}/Program_Chairs'],
                    note=openreview.api.Note(
                        content = {
                        'desk_reject_comments': { 'value': 'No PDF.' }
                        }
                    )
                )
        print(submission.number, "is desk rejected")
```

### Quickstart: Posting a Conference Review Workflow request with Python

The Conference Review Workflow request is most easily submitted through the [Host a Venue page](https://openreview.net/group?id=OpenReview.net/Support). Venues that submit several requests with the same settings, for example one per deadline, may find it easier to post them with the API 2 client. The request is checked the same way as the form: every term of the venue organizer agreement must be accepted, the submission deadline must be in the future, and the submission start date must come before it. `program_chair_emails` takes OpenReview profile IDs.

```python
import datetime
import openreview

client = openreview.api.OpenReviewClient(
    baseurl='https://api2.openreview.net',
    username='<your_username>',
    password='<your_password>'
)

request_invitation_id = 'OpenReview.net/Support/Venue_Request/-/Conference_Review_Workflow'
request_invitation = client.get_invitation(request_invitation_id)
agreement_items = request_invitation.edit['note']['content']['venue_organizer_agreement']['value']['param']['items']
venue_organizer_agreement = [item['value'] for item in agreement_items]

def utc_millis(year, month, day, hour=23, minute=59):
    return openreview.tools.datetime_millis(
        datetime.datetime(year, month, day, hour, minute, tzinfo=datetime.timezone.utc)
    )

client.post_note_edit(
    invitation=request_invitation_id,
    signatures=[client.profile.id],
    note=openreview.api.Note(
        content={
            'official_venue_name': { 'value': 'Example Workshop on Peer Review 2027' },
            'abbreviated_venue_name': { 'value': 'EWPR 2027' },
            'venue_website_url': { 'value': 'https://example.org/ewpr2027' },
            'location': { 'value': 'Online' },
            'venue_start_date': { 'value': utc_millis(2027, 9, 1, 0, 0) },
            'program_chair_emails': { 'value': ['~Program_Chair1'] },
            'contact_email': { 'value': 'pcs@example.org' },
            'submission_start_date': { 'value': utc_millis(2027, 3, 1, 0, 0) },
            'submission_deadline': { 'value': utc_millis(2027, 5, 14) },
            'expected_submissions': { 'value': 100 },
            'area_chairs_support': { 'value': True },
            'venue_organizer_agreement': { 'value': venue_organizer_agreement }
        }
    )
)
```

To try this on the dev site first, use `baseurl='https://api2.dev.openreview.net'`; see [How to test your venue workflow](how-to-test-your-venue-workflow.md).

## 2. Editing Notes

Editing notes in API2 is done the same way as creating notes except you need to additionally pass the ID of the note you are modifying. Then you can update any of its fields. The below example posts a Submission edit:

```python
# Get note
note_to_change = client_v2.get_note(<note_id>)
new_note_readers = [...]
new_note_content = {...}

# Post an edit
client_v2.post_note_edit(
    invitation=<venue_id>/-/Submission,
    signatures=[venue_id],
    readers=[venue_id],
    note=openreview.api.Note(
        id=note_to_change.id,
        readers=new_note_readers,
        content=new_note_content
    )
)
```

Notice the `invitation` that gets passed, `<venue_id>/-/Submission`. You can only make changes that that invitation allows. In this case, you won't be able to add new fields to a paper if the form doesn't already support it.

* PCs can use the `<venue_id>/-/Edit` invitation to skip validation and make any kind of edit to a note. For example, if you want to restrict a note's readers to only PCs and Authors. **Use this carefully** since there is no validation to help you.

**Editing fields:** To edit note fields, you can edit the note's `content`. This is a dictionary with the key as the field names. It can have the following structure:

```python
'authorids': {
    'readers': [ 'TC/2024/Conference', 'TC/2024/Conference/Submission1/Authors' ],
    'value': [ '~SomeFirstName_User1', '~SomeFirstName_User2' ]
},
```

The `value` is the value of the field, while the `readers` are who can see the field (see below).

So to update the `authorids` field, you would update `new_content['authorids']['value']`

{% hint style="info" %}
Please see the corresponding invitation to know what the value should look like, for example, if it accepts a list, a string, or another type of value.
{% endhint %}

**Editing field readers:** The visibility of individual fields can be controlled by adding, removing, or editing the `readers` property of each field. This takes a list of ID or group names.

Common types of readers are:

* `["everyone"]` - Public note, anyone can read it
* `[<venue_id>]` - Visible only to Program Chairs
* `[<venue_id>, <venue_id>/Senior_Area_Chairs]` - Visible only to Program Chairs and the whole SAC group
* `[<venue_id>, <venue_id>/Submission1/Authors]` - Visible to the Program Chairs and the authors of Submission1

{% hint style="info" %}
The readers for individual fields should always consist of a subset of the note readers.
{% endhint %}

### Quickstart: Update the readers of a note or field

One common edit to make in bulk to notes is updating the readers of a note. This can be done in the UI for common configurations, but if your venue needs further fine-grained control over readership (for example custom tracks, groups, etc), then you can use the Python Client to change the readers of any subset of notes programmatically. The following script will change the readers of a note or field within a note to the new list.

```python
#venue_id
venue_id = "<VENUE_ID>"
note_type = 'Official_Review' #Taken from the last part of the note invitation. Could replace with "Rebuttal", "Decision", "Metareview"
new_readers = ["<LIST_OF_NEW_READERS>"]  # options are 1) ['everyone'] or 2) list of either group names ("Program_Chairs") or Submission + Group Name ("Submission Authors").
field_to_change = None #use None to change readers of the note, or use the field name to change the readers of a field

#set up invitations
edit_invitation = f'{venue_id}/-/Edit' 
submission_invitation = f'{venue_id}/-/Submission'

#get a list of notes to edit (in this case all reviews)
submissions = client_v2.get_notes(invitation=submission_invitation,details = 'replies')
#reviews to edit
reviews=[openreview.api.Note.from_json(reply) for s in submissions for reply in s.details['replies'] if f'{venue_id}/Submission{s.number}/-/{note_type}' in reply['invitations']]
print(len(reviews))
notes_to_change = reviews

#change the readers of the notes
for note_to_change in notes_to_change:
    submission_number = client_v2.get_note(note_to_change.forum).number
    note_content = note_to_change.content
    if new_readers == ['everyone']:

         note_readers = ['everyone']

    else:
        #parse the new_readers:
        group_ids = []
        for g in new_readers:
            if g.startswith('Submission'):
                group_name = g.split(' ')[1]
                new_reader_group = client_v2.get_group(f'{venue_id}/Submission{submission_number}/{group_name}').id
                group_ids.append(new_reader_group)
            else:
                new_reader_group = client_v2.get_group(venue_id + '/' + g)
                group_ids.append(new_reader_group.id)
        #parse the new_readers:
        if field_to_change == None:
            note_readers = list(set(group_ids + note_to_change.signatures + [venue_id]))
        else:
            note_content[field_to_change]['readers'] = list(set(group_ids + note_to_change.signatures + [venue_id]))
        
    client_v2.post_note_edit(invitation=edit_invitation,
            signatures=[venue_id],
            note=openreview.api.Note(
                id=note_to_change.id,
                readers=note_readers,
                content=note_content
            )
        )


```

For more examples, see: how to [hide/reveal fields](../submissions-comments-reviews-and-decisions/how-to-hide-reveal-fields.md).

## 3. Deleting Notes and fields

Deleting notes should be used with caution as most changes can be done by editing a note, and once deleted, changes can be difficult to recover. Typically, we recommend deleting notes only in the case of testing a venue workflow on the dev site. To delete a note, you would post a note edit that includes a value (in millisecond time) for the `ddate` field, which has a value of `None` by default. An example is below:

```python
import datetime

venue_id = '<VENUE_ID>'
note_to_delete = client_v2.get_note('<NOTE_ID>')
time_now = openreview.tools.datetime_millis(datetime.datetime.now())

client_v2.post_note_edit(
    invitation=f'{venue_id}/-/Edit',
    signatures=[venue_id],
    note=openreview.api.Note(
        id=note_to_delete.id,
        ddate=time_now
    )
)
```

### Quickstart: Remove a field from a submission

Removing fields from submissions should be done sparingly. Oftentimes, changing the readers of the field its sufficient (see above), but in the case that you want to remove a field entirely, you can use the approach below. Setting a field's value to `{ 'delete': True }` removes that field and leaves the rest of the submission unchanged.

```python
venue_id = "<YOUR_VENUE_ID>"
forum_id_to_change = '123dsavdf'
field_to_delete = 'keywords'
submission = client_v2.get_note(forum_id_to_change)

client_v2.post_note_edit(invitation=f'{venue_id}/-/Edit',
    signatures=[venue_id],
    note=openreview.api.Note(
        id = submission.id,
        content = { field_to_delete: { 'value': { 'delete': True } } }
    ))
```

### Quickstart: Posting, editing, and deleting a test review

1. Posting a new review note:

```python
submission_number = '<SUBMISSION_NUMBER>'
venue_id = '<VENUE_ID>'

anon_groups = client_v2.get_groups(prefix=f'{venue_id}/Submission{submission_number}/Reviewer_', signatory='~Reviewer_One1')
anon_group_id = anon_groups[0].id

review_edit = client_v2.post_note_edit(
    invitation=f'{venue_id}/Submission{submission_number}/-/Official_Review',
    signatures=[anon_group_id],
    note=openreview.api.Note(
        content={
            'title': { 'value': 'Good paper, accept'},
            'review': { 'value': 'Excellent paper, accept'},
            'rating': { 'value': 10},
            'confidence': { 'value': 5},
        }
    )
)
```

2. Editing an existing review note, you must specify the note ID.

You can [get all reviews](../data-retrieval-and-modification/how-to-get-all-notes-for-submissions-reviews-rebuttals-etc.md#quickstart-getting-reviews-meta-reviews-comments-decisions-rebuttals), get a specific review, or get all reviews for one submission to edit (below):

```python
# Edit the review note

# Get all reviews for a submission
review_notes = client_v2.get_notes(
    invitation=f'{venue_id}/Submission{submission_number}/-/Official_Review'
)

# Get the review to edit
original_review = review_notes[0]

# Update the content of the review with the new content 
review_content = original_review.content
review_content['rating']['value'] = 6

# Step 2: Edit the review to update the rating
edited_review = client_v2.post_note_edit(
    invitation=f'{venue_id}/Submission{submission_number}/-/Official_Review',
    signatures=original_review.signatures, # Using the signatures from the original note
    note=openreview.api.Note(
        id=original_review.id,
        content=review_content
    )
)
```

3. Deleting a review note:

```python
import datetime

# Assuming the first one is the one we want to delete
note_to_delete = review_notes[0]

# Step 2: Post a deletion edit - to delete the whole review
deleted_note = reviewer_client.post_note_edit(
    invitation=f'{venue_id}/Submission{submission_number}/-/Official_Review',
    signatures=[anon_group_id],
    note=openreview.api.Note(
        id=note_to_delete.id,
        content=note_to_delete.content,
        ddate = openreview.tools.datetime_millis(datetime.datetime.now()))
)
```
