# How to Update Custom Max Papers for Reviewers or ACs

Reviewers have the option to submit a form requesting a custom number of papers to review. The range of this custom number is defined by the organizers of the venue. Reviewers can set this value during the recruitment period by submitting a form that creates a Note with the Invitation `<your_venue_id>/Reviewers/-/Recruitment`. Each time the committee's Conflict or Affinity Score step in the Workflow Timeline computes conflicts or scores, these notes are converted to Edges with the Invitation `<your_venue_id>/Reviewers/-/Custom_Max_Papers`.

{% hint style="info" %}
Refer to the invitation for edge configuration. You can view the invitation by going to: `https://openreview.net/invitation/edit?id=venue_id/role_name/-/Custom_Max_Papers`
{% endhint %}

**To create a reviewer's Custom Max Papers, you can do the following:**

1. If you have not done so, you will need to [install and instantiate the openreview-py client](../../getting-started/using-the-api/installing-and-instantiating-the-python-client.md).
2. Create an Edge object with proper params as in the example below:

```python
# For Reviewers
client.post_edge(openreview.api.Edge(
    invitation='<your_venue_id>/Reviewers/-/Custom_Max_Papers',
    head='<your_venue_id>/Reviewers',
    tail='~Profile_ID1',
    signatures=['<your_venue_id>/Program_Chairs'],
    weight=2
))
```

```python
# For Area Chairs
client.post_edge(openreview.api.Edge(
    invitation='<your_venue_id>/Area_Chairs/-/Custom_Max_Papers',
    head='<your_venue_id>/Area_Chairs',
    tail='~Profile_ID1',
    signatures=['<your_venue_id>/Program_Chairs'],
    weight=2
))
```

Please make sure the tail value is the profile id of the user. If you only have the user's email address, impersonate your venue first, since only venue accounts can look up profiles by email:

```python
client.impersonate('<your_venue_id>')
profile = openreview.tools.get_profile(client, 'reviewer@example.edu')
profile.id
```

**To change a reviewer's Custom Max Papers after it has been created, you can do the following:**

1. If you have not done so, you will need to [install and instantiate the openreview-py client](../../getting-started/using-the-api/installing-and-instantiating-the-python-client.md).
2. Retrieve the custom max papers edge for the reviewer or area chair. This edge will have the invitation `<your_venue_id>/Reviewers/-/Custom_Max_Papers` or `<your_venue_id>/Area_Chairs/-/Custom_Max_Papers` and the user's profile ID as its tail, so you can retrieve it like so:

```python
# For Reviewers
edges = client.get_edges(
    invitation="<your_venue_id>/Reviewers/-/Custom_Max_Papers",
    tail="~User_One1"
)
custom_max_papers_edge = edges[0]
```

```python
# For ACs
edges = client.get_edges(
    invitation="<your_venue_id>/Area_Chairs/-/Custom_Max_Papers",
    tail="~User_One1"
)
custom_max_papers_edge = edges[0]
```

The edge has a "weight" field. This represents the custom amount of papers they have agreed to review. To change it, you can set it to the new desired number of papers and repost the Edge.

```python
custom_max_papers_edge.weight = 2
client.post_edge(custom_max_papers_edge)
```

Once the edge is posted, it will appear in the reviewer's or area chair's console as the following image:

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2FzBM1SaSdTUTUX2mlHI4k%2Fimage.png?alt=media&#x26;token=d271ae63-681e-4d85-9119-3502af6133c6" alt=""><figcaption><p>Reviewer Console</p></figcaption></figure>
