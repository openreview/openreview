# Importing Papers to Your OpenReview Profile



OpenReview uses the papers on your profile to work out your expertise for reviewer matching, to find conflicts of interest, and to fill in your public profile. You can import papers from DBLP, ORCID and arXiv.

You can only import papers after your profile is active. The import buttons don't appear during profile registration, so finish activating your profile first, then go to **Edit Profile**.

| Source | How it works                                                                                                                                                | Instructions                                                                                                                                                                              |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DBLP   | Add your persistent DBLP URL in Edit Profile, then click **Add DBLP Papers to Profile**. Your profile must contain the exact name used on DBLP.             | [Importing papers from DBLP](https://docs.openreview.net/getting-started/creating-an-openreview-profile/importing-papers-from-dblp)                                                       |
| ORCID  | Add your ORCID URL in Edit Profile, then click **Add ORCID Papers to Profile**. Only externally sourced works with a DOI and publication date are imported. | [Importing publication data from ORCID to your profile](https://docs.openreview.net/getting-started/creating-an-openreview-profile/importing-publication-data-from-orcid-to-your-profile) |
| arXiv  | Open `https://openreview.net/forum?arxivid=<arXiv ID>` while logged in, then use **Authorship Claim** on the paper's page to link it to your profile.       | [Importing papers from arXiv](https://docs.openreview.net/getting-started/creating-an-openreview-profile/importing-papers-from-arxiv)                                                     |

To remove an imported paper, open **Edit Profile**, click the minus icon next to the paper, and click **Save Profile Changes**. This unlinks the paper from your profile; it doesn't delete it from OpenReview.

***

### Troubleshooting

| Message                                                                              | What to do                                                                                                                                                                       |
| ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _DBLP URL cannot be empty._                                                          | Enter your DBLP URL in Personal Links before clicking the import button.                                                                                                         |
| Import window asks for a **Persistent DBLP URL**                                     | Copy the persistent URL from the share menu on your DBLP page.                                                                                                                   |
| _Your OpenReview profile must contain the EXACT name used in your DBLP papers._      | [Add the DBLP name to your profile](https://docs.openreview.net/getting-started/creating-an-openreview-profile/add-or-remove-a-name-from-your-profile), save, then import again. |
| _DBLP import quota has reached_                                                      | Wait and try again later.                                                                                                                                                        |
| _ORCID URL is invalid._                                                              | Use the full form `https://orcid.org/0000-0000-0000-0000`.                                                                                                                       |
| _ORCID ID … is not found_                                                            | Check the ORCID iD is correct and the record is public.                                                                                                                          |
| _Your profile name must match with the ORCID url_                                    | Add the name from your ORCID record to your profile.                                                                                                                             |
| _No publications to import. Only publications posted by publishers can be imported._ | None of your ORCID works came from a publisher with a DOI and date. Try DBLP or arXiv.                                                                                           |
| _The Note … was not found_ (arXiv)                                                   | Check the ID is a new-style arXiv ID (like `2401.12345`) and the paper exists on arXiv.                                                                                          |
| _Import failed. Please try again later._ (arXiv)                                     | arXiv didn't respond. Try again in a few minutes.                                                                                                                                |
| _… publications failed to import. Please try again later._                           | Some papers didn't save. Open the import window again and re-select the ones still missing.                                                                                      |
