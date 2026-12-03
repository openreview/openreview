# How to do manual assignments

In venues created with the Conference Review Workflow there is no separate manual assignment mode: every committee gets the same assignment tools, and you choose how much of the work the matcher does. You can assign papers by hand in two ways.

### Assigning by hand before deployment

Use this when you want to build the assignments yourself but still review them before anyone is notified.

1. Open your Program Chairs console and, under **Timeline**, click **Reviewers Paper Assignment**. This opens the assignment page for the committee.

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2FKEscFNvgKwnP9lLQ5Irb%2FScreen%20Shot%202023-06-05%20at%202.49.33%20PM.png?alt=media&#x26;token=44b2bc11-1dd9-4d4a-8274-0dca47dc5ea7" alt="The Reviewers Paper Assignment link in the Timeline section of the Program Chairs console."><figcaption><p>The Reviewers Paper Assignment link in the Program Chairs console</p></figcaption></figure>

2. Create an assignment configuration and run the matcher, as described in [how to run a paper matching](../how-to-do-automatic-assignments/how-to-run-a-paper-matching.md). Conflicts and affinity scores are optional, but without them every reviewer-paper pair has a score of 0, so select **Yes** for **Allow Zero Score Assignments**.
3. When the configuration's status is **Complete**, click **Browse Assignments**. In the edge browser you can add, remove and replace the proposed assignments by hand, as described in [how to modify the proposed assignments](../how-to-do-automatic-assignments/how-to-modify-the-proposed-assignments.md).
4. [Deploy the proposed assignments](../how-to-do-automatic-assignments/how-to-deploy-the-proposed-assignments.md). Reviewers are added to their papers and notified only at this point.

### Assigning directly

Once you have deployed assignments, open the committee's **Paper Assignment** link and click **Edit Assignments** next to the deployed configuration. In the edge browser, use the **Assign** button to assign a reviewer to a paper. The assignment takes effect immediately and the reviewer is notified. See [how to modify assignments after deployment](../how-to-do-automatic-assignments/how-to-make-manual-assignments-with-the-edge-browser-after-deployment.md).

{% hint style="warning" %}
Deploying an assignment configuration replaces the assignments that are already deployed for that committee, including the ones you made by hand. Make your direct assignments after the last deployment.
{% endhint %}

### Assigning Area Chairs

The same goes for Area Chairs. Use the **Area Chairs Paper Assignment** link in the Program Chairs console instead.

<figure><img src="https://622636955-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FVorH499wd7ipUjYX5etp%2Fuploads%2FrOfRPD1R2Esl5AV5viJv%2FScreen%20Shot%202023-06-05%20at%204.06.37%20PM.png?alt=media&#x26;token=f112fd47-8892-444a-9c80-ff5fa12ea83d" alt="The Area Chairs Paper Assignment link in the Timeline section of the Program Chairs console."><figcaption><p>The Area Chairs Paper Assignment link in the Program Chairs console</p></figcaption></figure>

#### See also: [Enabling Reviewer Reassignment for Area Chairs](../how-to-enable-reviewer-reassignment-for-area-chairs.md)
