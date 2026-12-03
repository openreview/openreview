# How to Post a Custom Conflict

Conflicts are generated automatically by the Conflict step of each committee in the Workflow Timeline (see [how to set up paper matching](how-to-do-automatic-assignments/how-to-setup-paper-matching-by-calculating-affinity-scores-and-conflicts.md)). Sometimes Program Chairs additionally want to create custom conflicts between certain users and certain papers. This can be done by posting an edge to the conflict edge invitation for your venue.

{% hint style="warning" %}
When the Conflict step recomputes conflicts, for example after you save its **Policy** again, it deletes every edge on the conflict invitation, including your custom conflicts. Post custom conflicts after the last recomputation, or post them again afterwards. Giving them a label (step 5) makes them easy to find.
{% endhint %}

1. If you have not done so, you will need to [install and instantiate the openreview-py client](../../getting-started/using-the-api/installing-and-instantiating-the-python-client.md).
2. Determine the conflict invitation you will be using. If you are creating a custom conflict edge for a reviewer, it would be `<your_venue_id>/Reviewers/-/Conflict`. If it is for an Area Chair, it would be `<your_venue_id>/Area_Chairs/-/Conflict`.

```python
venue_group = client_v2.get_group(venue_id)
invitation = venue_group.content['reviewers_conflict_id']['value']
# For ACs: venue_group.content['area_chairs_conflict_id']['value']
```

3. Set a variable '`tail`' to the user you are generating the conflict for. Set a variable '`head`' to the ID of the submission you want to create the conflict for. For example:

```python
tail = "~User_One1"
head = "ggVj9Mmq2-a"
```

4. Set the readers of this conflict. In general, this should include your venue, anyone who might be making assignments for this group on that submission, such as its Area Chairs or Senior Area Chairs, and the `tail` of the edge. For a Reviewers conflict on submission 5 of a venue with Area Chairs and Senior Area Chairs, it looks like this:

{% hint style="warning" %}
Confirm who the readers should be by going to: `openreview.net/invitation/edit?id=<conflict_invitation>` and checking the readers.
{% endhint %}

```python
readers = [
    "<your_venue_id>",
    "<your_venue_id>/Submission5/Senior_Area_Chairs",
    "<your_venue_id>/Submission5/Area_Chairs",
    "~User_One1"
]
```

5. Optionally set a label for your custom conflicts. This can help you query and retrieve them later.

```python
label = "Custom Conflict"
```

6. Finally, create and post an edge with a weight of `-1` between the user and the paper. This will make the conflict a hard constraint.

```python
client_v2.post_edge(openreview.api.Edge(
   invitation = invitation,
   label = label, 
   weight = -1, 
   head = head, 
   tail = tail,
   signatures = [
    "<your_venue_id>"
   ],
   readers = readers,
   writers = [
    "<your_venue_id>"
]))
```

7. If you're posting a lot of conflicts, you can build a list of Edges and post them all at once with `post_bulk_edges`.

```
openreview.tools.post_bulk_edges(client=client_v2, edges=[list of conflict Edges])
```
