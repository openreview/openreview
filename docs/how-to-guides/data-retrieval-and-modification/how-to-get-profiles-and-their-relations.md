# How to Get Profiles and Their Relations

{% hint style="info" %}
Profiles do not include email addresses, unless the profile is your own. To get the preferred emails of the users in your venue, see [How to get email addresses](../communication/how-to-get-email-addresses.md).
{% endhint %}

### Querying profiles

You can retrieve an individual's OpenReview profile object by their profile ID:

```python
profile = client.get_profile('~Jane_Doe1')
```

If you want to query more than one profile at a time, you can use our tools module:

```python
profiles = openreview.tools.get_profiles(
    client,
    ids_or_emails=['~Jane_Doe1', '~John_Smith1']
)
```

{% hint style="info" %}
Only venue accounts can look up profiles by email address. To query by email, impersonate your venue first with `client.impersonate('<your_venue_id>')`; see [How to get email addresses](../communication/how-to-get-email-addresses.md).
{% endhint %}

If you want to get all the profiles and their publication, you can use the previous call and add the parameter `with_publications=True`

If you want to query the profiles of each author per submission, then you can get [all submissions for your venue](how-to-get-all-notes-for-submissions-reviews-rebuttals-etc.md#quickstart-getting-all-submissions) (click the link to learn how to get different submissions) and then loop through each submission getting the author IDs and querying the profiles.

```python
# API 2 example of getting author profile data for accepted submissions

submissions = client.get_all_notes(content={'venueid':'Your/Venue/ID'})

author_profiles = []

for submission in submissions:
    author_profiles = openreview.tools.get_profiles(client, submission.authorids)
    # you can loop through author_profiles and get data for each profile
    
```

### Finding profile relations

Relations can be extracted in two ways: (1) from the Profile object itself, or (2) from coauthored Notes in the system.

Getting stored relations:

```
>>> profile = client.get_profile('~Jane_Doe1')
>>> profile.content['relations']
[{'name': 'Alex Kim',
  'username': '~Alex_Kim1',
  'relation': ...,
  'start': 2016,
  'end': None},
 {'name': 'John Smith',
  'username': '~John_Smith1',
  'relation': ...,
  'start': 2016,
  'end': None}]
```

Getting coauthorship relations from Notes:

```
>>> profile_notes = client.get_notes(content={'authorids': profile.id})
>>> coauthors = set()
>>> for note in profile_notes:
>>>    coauthors.update(note.authorids)
>>> coauthors.remove(profile.id) # make sure that the list doesn't include the author themselves
>>> print(sorted(list(coauthors)))
```
