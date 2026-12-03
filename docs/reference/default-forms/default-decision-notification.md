# Default Decision Notification

Venues created with the Conference Review Workflow email decisions to authors through **Create Author \<Option> Decision Notification** steps in the Workflow Timeline, one step per decision option. A new venue has two, for **Accept** and **Reject**. Every step for an accepting decision option starts with the default accept message below, and every other step starts with the default reject message. You can edit the subject and message of each step under **Templates**. To do that and send the emails, see [How to Send Decision Notifications Using the UI](../../how-to-guides/communication/how-to-send-decision-notifications-using-the-ui.md).

`<venue short name>` is replaced by your venue's short name when the step is created. **Do not remove the tokens in curly braces.** They are filled in for each submission:

* `{submission_number}` and `{submission_title}`: the submission's number and title.
* `{formatted_decision}`: the decision fields selected under **Fields To Include**, one per line.
* `{submission_forum}`: the submission's ID, used in the link to the submission.
* `{{{{fullname}}}}`: the recipient's name. Keep all four braces on each side.

### Default subject

All steps use the same default subject. It can only use `{submission_number}` and `{submission_title}`.

{% code overflow="wrap" %}
```
[<venue short name>] The decision for your submission #{submission_number}, titled "{submission_title}" is now available
```
{% endcode %}

### Default accept message

{% code overflow="wrap" %}
```
Hi {{{{fullname}}}},

We are delighted to inform you that your submission has been accepted. Congratulations!

{formatted_decision}
To view this paper, please go to https://openreview.net/forum?id={submission_forum}

Best,
<venue short name> Program Chairs
```
{% endcode %}

### Default reject message

{% code overflow="wrap" %}
```
Hi {{{{fullname}}}},

We regret to inform you that your submission was not accepted. We encourage you to consider the feedback provided and submit to future venues.

{formatted_decision}
To view this paper, please go to https://openreview.net/forum?id={submission_forum}

Best,
<venue short name> Program Chairs
```
{% endcode %}

### What authors receive

With **Fields To Include** set to `decision` and `comment`, an author of an accepted submission receives:

{% code overflow="wrap" %}
```
Hi Jane Doe,

We are delighted to inform you that your submission has been accepted. Congratulations!

**decision**: Accept
**comment**: Congratulations on your acceptance.

To view this paper, please go to https://openreview.net/forum?id=<submission id>

Best,
<venue short name> Program Chairs

Please note that responding to this email will direct your reply to <venue contact email>.
```
{% endcode %}
