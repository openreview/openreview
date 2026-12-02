# How to Add and Remove Members from a Group

The program committee is represented as a group, like Reviewers, Area Chairs, Action Editors, etc. Each of these groups have a property 'members' that can contain a set of groups. Email addresses and profile ids are also represented as groups.

### **Adding Members to the Group**

If you want to build you own group of reviewers, you can simply add them as members to the group.

**Using the Group Editor**

1. Access the group editor at the following URL, replacing `group_id` with the actual ID of your group: `https://openreview.net/group/edit?id=group_id`
2. Under the Group Members section select the text box area, add their profile ID or email, and click on Add to Group

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2F5ELcFsHISvH8O8hffC3t%2Fimage.png?alt=media&#x26;token=550d8611-283e-4330-b6c7-7274108f40a1" alt=""><figcaption><p>Group UI</p></figcaption></figure>

**Using the Python Library**

To add members using the python client, utilize the `add_members_to_group` function:\
\
`client.add_members_to_group(group, ['~Jane_Doe1', '~John_Smith1'])`

Replace `group` with your target group's ID, and include the profile ids or emails of the members you wish to add in the list.

### Removing Members from the Group

Should you need to remove members from a group, you can also use the group editor or the python library.

**Using the Group Editor**

1. Access the group editor at the following URL, replacing `group_id` with the actual ID of your group: `https://openreview.net/group/edit?id=group_id`
2. In the Group Members section, locate the profiles/emails of the members you wish to remove.
3. Select the profile ID or email and click 'Remove' or 'Remove Selected' to delete them from the group.

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2FKw8kkMuo1WHlZo6BtCfX%2FScreen%20Shot%202024-02-05%20at%204.35.17%20PM.png?alt=media&#x26;token=a9068469-79ca-49cc-a6db-37ee867dc2f0" alt=""><figcaption><p>Group UI</p></figcaption></figure>

**Using the Python Library**

To programmatically remove members using the python library, utilize the `remove_members_from_group` function:

```python
client.remove_members_from_group(group, ['~Jane_Doe1', '~John_Smith1'])
```

Replace `group` with your target group's ID, and include the profile ids or emails of the members you wish to remove in the list.
