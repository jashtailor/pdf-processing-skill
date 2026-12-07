# Document pipelines break down into Parse, Retrieve, Extract, and Evaluate, and decision mo

- URL: https://www.instagram.com/reel/DgIw8wrhwJb/
- Date: 2026-11-24 12:02:03 (as returned by instagram-cli `created_at`)
- Type: reel
- Media type: video
- Author: @isaac_flath (Isaac Flath)
- Likes / comments at collection (2026-11-30): 90 / 5

## Caption

Document pipelines break down into Parse, Retrieve, Extract, and Evaluate, and decision models fit best in Retrieve and Extract.

Retrieve: Tag document types and binary facets without retraining a classifier every time you add or change a facet.

Extract: After code confirms a cited quote exists on the page, check whether that passage actually supports the extracted value.

The walkthrough ends with 2 issues I see with decision model usage. Quick summary of one of the topics from the PDF to Production course Joe and I taught a couple weeks ago.

## Visual content

Source: automated media description returned by instagram-cli `media-understanding`. The CLI exposes no media file or frame, so the video/image was not viewed directly; the description below is the only visual evidence and is reproduced as returned.

A man with glasses and a black shirt explains a four-part document processing framework: Parse, Retrieve, Extract, Evaluate. He focuses on how 'decision models' fit into retrieval and extraction, comparing them to search filters like selecting brand and size when shopping for pants. Using physical printouts of a Bank Statement, Pay Stub, and Employment Agreement labeled with sticky notes, he demonstrates tagging documents by type and facets like equity compensation, then filtering them. He details verification methods: using OCR to get source text and fuzzy matching to confirm a quoted citation actually exists in the document (catching 'quote not in document' hallucinations), and using a decision model to check if the passage supports the extracted value (catching 'unsupported meaning' hallucinations). He warns about two common mistakes: improperly setting thresholds for binary decisions, which involves a precision versus recall trade-off, and ignoring position bias in decision models, where the order of options can affect the outcome. The presentation is calm, instructional, and uses visual aids throughout.

### On-screen or spoken text quoted in the description

- [none quoted]

### Gaps

- Exact slide/overlay text, terminal output, table cells, and chart values beyond what the description quotes: [not visible]
