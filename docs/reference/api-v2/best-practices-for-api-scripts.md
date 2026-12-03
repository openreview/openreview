# Best practices for API scripts

The API at `https://api2.openreview.net` serves both the website and every script that reads or posts data, so it limits how much a single client can ask of it at once. Scripts that follow the practices on this page stay within those limits without having to track them, whether they use the Python client or plain HTTP requests.

Create the client with your username and password, as shown in [Installing and Instantiating the Python client](../../getting-started/using-the-api/installing-and-instantiating-the-python-client.md). A client created with only a `baseurl` sends requests without a token and gets this error.

Logging in does not limit what you can see: you get everything that is public, plus whatever your profile is a reader of.

## Use the `get_all_` functions to fetch data in batches

The API returns lists in pages, and one request never returns every result of a large query. Instead of paging through the results yourself, use the client's `get_all_` functions, which request every page for you and return the full list:

* `get_all_notes`
* `get_all_groups`
* `get_all_invitations`
* `get_all_edges`
* `get_all_tags`

```python
submissions = client.get_all_notes(invitation='Your/Venue/ID/-/Submission')
```

Use `get_notes`, `get_groups` and the other single-page functions only when you want the first few results, not all of them.

## Use `get_all_attachments` to download files in batches

To download the PDFs or other files of every submission in a venue, use `openreview.tools.get_all_attachments` instead of requesting each file on its own. It downloads the files in batches and saves them to a directory named after the field, or to `output_dir` if you pass one:

```python
files = openreview.tools.get_all_attachments(client, venueid='Your/Venue/ID', field_name='pdf')
```

## Let the client retry when the API is busy

When a script sends too many requests in a short time, the API answers `429 Too Many Requests` and says how long to wait. `openreview.api.OpenReviewClient` handles this for you: it waits, prints a `Retrying request: ...` line, and sends the request again. It does the same for `500`, `502`, `503` and `504` responses, and raises `openreview.OpenReviewException` if every retry fails.

Requests that read data are always retried, and so is posting edits (`post_note_edit`, `post_invitation_edit` and `post_group_edit`), because posting the same edit again gives the same result. Other posts, such as sending messages, are not retried, so catch `openreview.OpenReviewException` around them.

Sending requests in parallel, from several threads or several copies of a script, does not make the work finish sooner: the requests reach the limit sooner and then spend the time waiting. Run one script at a time and let the `get_all_` functions batch the work.

If you write your own HTTP client, do what the Python client does: on a `429`, wait for the number of seconds in the `Retry-After` header and send the request again.

## Spread out posts to the same invitation

Some invitations, such as a venue's submission invitation, limit how many edits each user can post to them in a period of time. A script that goes over that limit gets a `403` response named `HumanVerificationRequiredError`. The website shows a verification check in this case, but a script cannot complete it, so it has to stop and try again later. Scripts that post many edits to one invitation, such as many submissions, should spread them out over time.

## Keep openreview-py up to date

The API rejects requests from outdated versions of `openreview-py` with a `426` response named `ClientVersionError`. The error message names the oldest version that is still accepted. Upgrade with:

```bash
pip install --upgrade openreview-py
```
