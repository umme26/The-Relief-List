# The Relief List

A simple, private-in-your-browser tool to compare beneficiary records from a
union council register, a volunteer survey, and a partner organisation.

**Open the app:** https://umme26.github.io/The-Relief-List/

## Try it

Open `index.html` in a modern web browser. There is no setup, server, or
installation. Choose **Try the example**, then **Find possible matches** to
see the review workflow.

## Use your lists

For each source, paste the records or choose a CSV / text file. Use one person
per row, with the name first. Add age, village/address, and other details in
following columns, separated by commas or tabs. A header row is optional.
Common headers such as `Name`, `Age`, `Village`, `Location`, and `Other details`
are understood. Quoted commas in CSV fields are supported.

The tool compares names and the available age and location information across
different sources. Suggestions are based on similar spelling plus location,
very similar names alone, or similar names and close ages. Each suggestion
shows the name similarity and what location and age information agrees or is
missing. The name percentage is spelling similarity, not the probability that
the people are the same. Other notes are shown to help the reviewer but are not
used to suggest matches.

Suggestions are only prompts for a human review: the tool never decides that
two records are the same person. Mark a pair **Same person**, **Different
people**, or leave it undecided. Only confirmed pairs are grouped in the
reviewed list. Unlinked records stay separate, and the downloaded CSV labels
them as not confirmed unique.

## Privacy and limitations

All processing happens in the open browser tab; the lists are not uploaded or
saved by the page. Closing or refreshing the tab clears the working data.
Download the reviewed CSV if needed and store it securely.

Similar names and locations can refer to different people, and the same person
can be written in very different ways. Missing details (including a father's
name) may prevent a useful suggestion. Check source records and local knowledge
before distribution; this tool does not determine eligibility or make a final
distribution list.
