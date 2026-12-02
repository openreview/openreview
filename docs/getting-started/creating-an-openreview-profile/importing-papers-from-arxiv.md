# Importing papers from arXiv

If a paper of yours is on [arXiv](https://arxiv.org/) but not in [DBLP](importing-papers-from-dblp.md), [ORCID](importing-publication-data-from-orcid-to-your-profile.md) or the [ACL Anthology](finding-and-adding-your-acl-anthology-url-to-your-profile.md), you can import it from arXiv and then claim your authorship so it appears on your profile.

Any logged-in OpenReview user can import an arXiv paper. The import copies the paper's metadata from arXiv: title, authors, abstract, primary subject area, and a link to the PDF hosted on arXiv. The PDF itself stays on arXiv.

### Import the paper

1. **Find the arXiv ID of the paper.** It is the number in the paper's arXiv URL. For `https://arxiv.org/abs/2502.10875`, the ID is `2502.10875`.
2.  **Open the import URL.** While logged in to OpenReview, go to:

    ```
    https://openreview.net/forum?arxivid=<arXiv ID>
    ```

    For example, `https://openreview.net/forum?arxivid=2502.10875`. If you are not logged in, you are asked to log in first and then brought back to this URL.
3. **Wait for the paper's page to load.** OpenReview looks the paper up on arXiv and opens its forum page in OpenReview. Copy the page's URL (`https://openreview.net/forum?id=…`) if you want to return to it later.

{% hint style="info" %}
OpenReview always imports the **latest version** of the paper on arXiv. A version suffix in the ID, such as `2502.10875v1`, is accepted but does not select that version.

If the paper has already been imported, the import URL opens the existing page instead of creating a second copy. If arXiv has a newer version than the one in OpenReview, the existing page is updated to it, and authors who have already claimed the paper stay linked.
{% endhint %}

Only arXiv IDs in the current `YYMM.NNNNN` format (for example, `2502.10875`) can be imported. Older IDs such as `hep-th/9901001` are not supported, and an ID that does not exist on arXiv shows a "not found" error.

### Claim your authorship

Importing a paper does not link it to anyone's profile, including the person who imported it. Every author of the paper claims their own position in the author list.

Before you claim, make sure the author name exactly as it is written on arXiv is one of the names on your OpenReview profile. If it is not, [add that name to your profile](add-or-remove-a-name-from-your-profile.md) first.

1. On the paper's forum page, click **Edit** and choose **Authorship Claim**.
2. Fill in the form:
   * **Author Index**: your position in the paper's author list, counting from **0**. The first author is `0`, the second is `1`, and so on.
   * **Author Id**: your profile ID, for example `~Jane_Doe1`. See [Finding your profile ID](finding-your-profile-id.md).
   * **Author Name**: the name that belongs to that profile ID, for example `Jane Doe` for `~Jane_Doe1`.
3. Submit the form. The paper now appears in the publications on your profile.

The claim is rejected, with an error that names the problem, if:

* the **Author Name** is not the name of the **Author Id** you entered,
* the **Author Id** is not one of the IDs on your profile,
* the name at that **Author Index** does not match any name on your profile, or
* the **Author Index** is outside the author list.

### Remove your authorship

If you claimed the wrong position or the paper is not yours, open the paper's forum page, click **Edit** and choose **Author Removal**. Enter the same **Author Index**, and in **Author Name** the name belonging to the profile ID linked at that position, then submit the form.
