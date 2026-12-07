---
name: pdf-document-processing
description: Practical craft for setting up and testing document-extraction agents on PDFs, scans and forms — building the test set, checking the output, knowing which pages are hard, and reading tool claims. For the person who configures and tests extraction in a product's own interface, not the person who picks text-reading engines or writes code.
---

# Getting information out of documents, reliably

Distilled from 180 posts collected from Isaac Flath (@isaac_flath), mostly June–November 2026.
See "Where this comes from" for what the source misses.

## When to use this

Use it when you are setting up a document-reading agent — telling it which fields to pull
from invoices, contracts, forms, drawings or scans — and deciding whether what comes back is
good enough to trust. It assumes you work in a product's own interface: you write the
instructions, pick the test documents and decide what "correct" means, but you don't choose
the software that reads the page and you don't write code. The two places where code is
genuinely needed (arithmetic on extracted numbers, counting fields) are called out so you
can ask an engineer.

## Core principles

- **Reading the page is the first thing that breaks, and the step people skip testing.**
  Every answer, dashboard and rule downstream inherits what the reader got wrong, and you'll
  debug the wrong layer for days.
- **Getting the words right is the easy half.** The usual failure is a correct value in the
  wrong row or column, or merged with its neighbour, and nothing looks broken. One value of
  `51` was lifted into the column heading and its row came back empty — "is 51 on this
  page?" passes.
- **Start from the failure that would break the product**, not from "which reader is most
  accurate." That tells you which fields matter, which checks to write, and which pages
  belong in the test set.
- **"Which reader should I use?" has no answer on its own.** What the product needs — whether
  users must click back to the source, whether you need structured records or just text, where
  it has to run, what it can cost, how fast it has to come back — narrows you to a *group* of
  candidates. You compare inside that group. Jump straight to a comparison and you are weighing
  up things that were never interchangeable. Isaac puts the same point the other way round:
  choosing the model is **step 1 of a seven-step roadmap**, and it is where most people stop.
  The seven steps are on a carousel whose slides were not captured, so they can't be listed
  here — what survives is the proportion. Model choice is the smallest part of the job, and
  the rest of this document is about the part that gets skipped.
- **No tool wins everywhere, so test on your own pages.** On one page the cheap option is
  right and the expensive one wrong; on the next it flips. Two tools agreeing isn't proof
  either is right — only a person's labelled answer is. Agreement is still worth recording,
  because *dis*agreement is a cheap way to pick the pages a person must check: one team builds
  its labels by running eight readers over the same table, keeping the answers that agree and
  sending the rest to a person. They say themselves that models can still all agree on the
  same wrong answer. And a majority is not a decision either: on a handwritten 1924 diary line,
  two readers (a vendor OCR API and LightOnOCR-3-4B) read the departure time as 7:37 P.M. and a
  third (Surya) read 9:37 P.M. Isaac left the value unverified rather than going with the two,
  because the handwriting itself does not settle whether the digit is a 7 or a 9. Counting votes
  would have produced a confident answer the page cannot support.
- **A leaderboard position is not information until you know what is in the benchmark.** Top
  of the table tells you nothing on its own — ask which pages were scored, and look at the
  examples. Real intake does not look like benchmark data: the requests Isaac gets are tables,
  scans, charts, and detailed blueprints with parts lists to pull off them, while public
  benchmarks lean towards simpler text pages. He flags a selection effect — people bring him
  their hardest pages — but the direction of the gap is the point.
- **Make checking cheap, then measure what it costs you.** If every answer points back to
  the spot on the page it came from, a person confirms it in seconds. A teacher converting
  maths worksheets said checking fell from hours to five or ten minutes — that, not the
  score, was the win. If checking costs what doing it by hand costs, you saved nothing.
  Isaac's own pipeline does this at the level of the single flagged field: it keeps the crop of
  the spot the value came from, so a reviewer hovers over the flag and sees the original marks
  without hunting for them. He describes that as what makes an imperfect system trustworthy —
  people can check it instead of taking its word.
- **Cost and speed are results, not footnotes.** On one timetable a plain, non-AI table
  reader matched a large image-reading model, 46% faster and 78% cheaper. Spend the
  expensive reader only on pages that need it.
- **Ask for the shape you need.** Requesting structured records, or HTML instead of plain
  text for tables with merged cells, has fixed more problems than switching tools — plain
  text can't say "this heading covers four columns." Usually a setting you control.
- **Ask which model is reading the image inside the product.** The same tool can pass or fail
  on the same page depending on what is plugged into it. One table-rebuilding tool, left on
  its small default image model, misread every label and duration on a chart; the same tool
  with a larger image model read all six values correctly. Before you write a tool off, find
  out whether that part is a setting you can change.
- **A wrong answer tells you the system failed, not where to fix it.** Two kinds of test do
  two different jobs: one checks whether the whole system finished the user's task, the other
  checks a single step on its own so you can improve that step faster and more cheaply. You
  need both. When the whole-system test fails — Isaac's three examples are a misread financial
  subtotal, a missing medical record, and a sink counted twice across floor plans — start from
  the task that failed, trace the error back through the system to the step that broke, and
  build a smaller test for just that step. (The summative-versus-formative walkthrough is from a
  caption only, so the three examples are named here, not shown.) On a route with several steps,
  the way you trace it back is to read the record of what each step did and handed on — Isaac
  walks through a three-stage route (a fast first pass, then a step that finds the layout, then
  a step that transcribes it) and inspects those step-by-step records to see which stage the
  error entered at. He goes through the successes as well as the failures — the same habit as
  step 8 of the method below, applied one step at a time instead of to the finished answer.
- **When a reader mangles the layout, change the reader or cut the page down — don't patch the
  output.** A table-rebuilding tool merged one state's poverty figure into the next state's
  row and left the first row blank; Isaac calls unpicking that afterwards by splitting cells
  "incredibly difficult and very brittle," and a different reader kept the two rows apart. On a
  conference poster whose table came back with every finding filed under the last of three
  headings, cropping the page down to just that table made the *same* reader read it correctly.
  His standing advice for a page carrying several different things at once is a step that
  identifies the pieces first and sends each to the reader that suits it, rather than one pass
  over the whole sheet.
- **A second reader succeeding on the same page tells you the page is fine and the reader
  isn't.** On a Fed table that slid one reader's headings out of place, another read every
  heading correctly — which settles the question of whether the page can be extracted at all,
  and stops you redesigning around a difficulty that isn't there.
- **A made-up answer can fail in two different places, so check it in two steps.** Isaac
  breaks a document pipeline into four stages — Parse, Retrieve, Extract, Evaluate — and
  the checking in Extract works like this. First, a plain text match confirms the quote the
  agent cites actually exists on the page; that catches the invented quote. Then a model
  reads that passage and judges whether it actually supports the extracted value; that
  catches the real quote attached to a value it doesn't back. Either check alone passes
  the other kind of error.
- **Sorting documents is a model job you can change without rebuilding anything.** In the
  Retrieve stage — finding and sorting the documents before anything is pulled from them —
  a model can tag each document's type and its yes/no features (Isaac's examples: bank
  statement, pay stub, employment agreement, and features like "has equity compensation"),
  the way filters sort search results by brand and size. Adding or changing a feature
  means changing the instructions, not retraining a classifier each time.
- **You cannot tell whether a change to your instructions helped by reading the instructions.**
  Two people ran the same question through a carefully written instruction, a stripped-down
  version of it, and no instruction at all. The answers were all over the place, and no
  instruction at all came much closer than either of them expected. Change one thing, run it
  against the test set, and read the answers.

## Setting the output shape, inside the vendor UI

"Ask for structured records" and "ask for HTML instead of plain text" are not code you write —
they're a setting or an instruction you choose inside the product you already use.

- **Look for a format or output-type setting first.** Most extraction tools have a dropdown,
  toggle, or schema field somewhere in the agent or workflow configuration — words like "output
  format," "response type," "schema," or "structured output." Picking "JSON" or "structured"
  instead of "plain text" or "markdown" is usually the entire change.
- **No dropdown? Say it in the instructions box.** If the tool only takes a written prompt, you
  can ask for the shape in plain words in the same box where you describe what to extract: "return
  one record per row, with fields named X, Y, Z" or "return the table as HTML, not plain text."
- **"HTML instead of plain text" exists to fix one specific thing: a heading that spans more
  than one column.** Plain text and plain Markdown tables can only put a heading over a single
  column. HTML can say "this heading covers four columns," which is why it survives a
  merged-heading table that plain text flattens into a misaligned row. The clearest example:
  on a drug side-effects table where each body-system heading was one merged cell across four
  columns, a table-rebuilding tool writing Markdown dropped each heading into the first cell —
  which mostly works, until the heading is long. "Respiratory, Thoracic, and Mediastinal
  Disorders" split, and the word "Disorders" landed in the second cell, which is a numbers
  column. Stray text in a numbers column breaks any arithmetic you do on it; you cannot add up
  "7 (3%)" and "Disorders". Readers asked for HTML kept the merged heading whole. If you can't
  get HTML, the stray text has to be found and removed before any calculation — ask an engineer.
- **A new output shape is still a change — test it like one.** Run it through your test set
  before you trust that "structured" fixed anything; don't just take the setting's word for it.
- **Look for a speed/cost tier setting too, before deciding a tool is too slow or expensive.**
  Vendor UIs can offer several modes — "fast/turbo" vs "cost-effective" vs "high-accuracy/agentic"
  — that return identical values at very different speeds and costs. One comparison found Turbo
  3–4x faster than Cost Effective with no accuracy difference on the same pages, just more
  credits per page; a separate, slower "Agentic" tier existed for the hard documents that need it.
  Picking the mode is often the fix, not switching vendors.
- **For charts, pick the shape by the question you're answering, not by whatever the pipeline
  defaults to.** A plain-text description ("productivity trending up over the period") is
  enough for search. Pulling the underlying numbers into a table or CSV is what answers a
  specific numerical question. Redrawing the chart as an editable vector (SVG, Mermaid) only
  matters if you need to edit or reuse the drawing itself. These are three different requests to
  the same tool — ask for the one that matches what you actually need.

## The test-first method

1. **Name the wrong answer that would cause real damage** — a wrong signature status on a
   contract, a wrong amount on a loan file. Build the test around it.
2. **Write down what you need**: which fields, in what order, whether users must be able to
   click from an answer back to the page, whether you want an exact copy of what is printed or
   a tidied-up version, and what it has to cost and how fast it has to come back. This list is
   what decides which readers are candidates at all.
3. **Collect 50–100 typical pages** — typical of real intake, not the clean samples. Put the
   hard cases in on purpose: faded signatures, rotated scans, handwriting, drawing sheets.
   Treat that count as a start, not a finish: variety matters more than volume, and the set
   keeps growing as new document types arrive. Isaac spent over two months labelling daily and
   still did not have enough different kinds of page.
   - **Week one:** pull together your first 50–100 pages — enough of each page type you actually
     receive, plus a handful of the hard cases above — and run the whole method once, end to
     end, to get a real answer on the failure named in step 1. Don't wait for a bigger or
     cleaner set before starting; a small real test beats a long delay building a perfect one.
   - **After that, growing the set means adding, not re-collecting.** Add a few pages whenever a
     new document type, vendor, or edge case shows up in real use. It's an ongoing habit attached
     to normal work, not a second scheduled collection effort — the set is never really finished.
   - **Grab any page that checks itself.** A page that states its own arithmetic is worth more in
     a test set than a page you can only grade field by field, because redoing the sum tells you
     both that the values were read right and that they still make sense together. Isaac's example
     is a tariff table printing its own column rule, "(6) = (5) - (1) - (2)": redo it on April's
     figures and you get $566,589, which is the number printed on the page. Subtotals, cross-foots
     and any printed formula do the same job. He calls these excellent evaluation data, and they
     cost you nothing to label.
4. **Have people write the right answers down first**, field by field. That human-labelled
   set *is* the test. An automatic scorer, AI grader included, only copies those judgments so
   they can run at scale — it comes second, never first. This is skilled, slow work, not a job
   to hand to whoever is free — reading a bad page well is itself a skill, and most teams never
   build a set of their own. When a page is too degraded for a person to read with confidence,
   settle the answer from outside the page — look the product or the form up — rather than taking
   any reader's version of it.
5. **Score exact matches, field by field** — not "did it roughly get it." Split failures into
   misread, missing and invented: "82%" doesn't tell you what to fix, "eleven invented" does.
   Record each failure *on the page*: mark the spot it happened, write what went wrong, and tie
   that note to the answer it came from. A plain list of notes is unsearchable a week later —
   "where was the 9 read as a 3?" — and a marked-up page is not.
   - **Decide how a genuinely unreadable value scores before you meet one.** Some values cannot
     be read correctly by anybody, because the page is ambiguous: a handwritten digit that is
     either a 7 or a 9. Isaac counts his own pipeline as *passing* that case — not because it
     got the time right, but because it declined to settle the digit, marked the value as
     unverified, and showed the crop and citation so a person could judge the marks themselves.
     Score it the same way: declining to pick, with the uncertainty marked, is a pass, and a
     confident transcription of an ambiguous mark is a failure even when it happens to be the
     likelier reading. Score it the other way round and your test rewards whichever reader hides
     the problem best.
6. **Compare accuracy, cost and speed together** — and record them per page and per reader,
   not just as one average. That per-page gap is what tells you which pages actually need the
   expensive reader, and it is usually smaller than expected. Put it as a question anyone can
   answer: is five more points of accuracy worth three more seconds on this page? Send
   licensing and hosting questions to an engineer before anything ships. Run-it-yourself versus
   buy-a-vendor is not just the invoice, either: a vendor only looks dearer if you price your own
   engineering time at zero, and working out which vendor actually fits your pages costs real time
   too. Isaac describes that call as genuinely tricky rather than obvious in either direction.
7. **Decide where failures go** — re-read the page, send only the failed fields to a
   different reader, or route the document to a person. Readers disagreeing with each other is
   a good trigger for that last route, even when you cannot say which one is wrong. When several
   readers disagree, try an automated repair pass and re-check agreement before sending to a
   person — but still send it if agreement stays low.
   - **"Held for review" is a state to design, not just a queue to dump into.** On a form where
     two readers disagreed on a handwritten surname — one read "Jaferi", the other "Jaffri" —
     Isaac's pipeline left the accepted value empty rather than picking a side, marked the field
     as needing review, kept *both* original readings, and attached the crop of that spot on the
     page. The page showed the surname written one letter per box, so a person settled it in
     seconds: the double F was right. The record then changed to the accepted value plus a status
     saying a person had checked the source. Ask for the same four things wherever you can set
     them: no value guessed in, a status on the field, every reader's answer retained, and the
     crop. An empty field with a status is honest; a field quietly filled with the wrong one of
     two readings is not, and nothing downstream can tell the difference later.
     Two readers against one changes nothing about this. On a handwritten 1924 diary line, a
     vendor OCR API and LightOnOCR-3-4B both read the departure time as "7:37 P.M." while Surya
     read "9:37 P.M."; Isaac still held the time unverified, because the page is ambiguous about
     whether the digit is a 7 or a 9 and three readers voting cannot make it less so.
     Ask for a fifth thing as well: the uncertainty has to survive into wherever the value is
     *shown*, not just sit in the field's record. His timeline printed the entry as "New Haven
     7:37 P.M.?" — the question mark is doing the work, telling whoever reads the finished output
     that this one is low-confidence, with the citation and crop behind it so they can look. Note
     he did display the likelier reading here, where the surname case left the value empty; what
     holds in both is that the output never presents an unsettled value as settled.
8. **Read a sample of the ones that passed.** Automatic checks only catch mistakes you
   already thought of. This is the step everyone skips.
9. **Rerun your baseline when the scoring changes** — numbers from two versions of a scoring
   tool aren't comparable. A day-to-day set of 10–40 examples is normal, but one that small
   gets tuned into meaninglessness if you stop reading actual cases.
10. **Keep a second, standing test set, separate from this project's set.** This one is a
    personal library of varied real documents — financial tables, census forms, charts, patent
    diagrams, loan documents, handwriting, watermarks — that you reuse every time a new tool or
    model claim shows up. It lets you sanity-check a claim in minutes instead of building a test
    set from scratch each time a new one appears.

## Checking habits

Each habit, and what it catches.

- **Check the label together with its value.** *Catches* a right value on the wrong field. A
  manufacturer field came back as `BSM` instead of `B & W`, placed *before* its own label;
  "does this text appear on the page" passed. Check whole rows the same way — a value that
  drifted out of its cell still exists somewhere.
- **Ask for the condition a value depends on as its own field.** *Catches* a correct number
  that means nothing on its own. A chip datasheet gave the allowed error as ±3.0 mV at 25°C and
  ±4 mV across −40°C to +85°C. A general image model, given a plain "read this page"
  instruction, returned both limits with the temperature condition left empty — so nothing in
  the output said which limit applied. Naming the condition in the instruction got it back.
  Wherever a value on your pages is only valid under a stated condition — a temperature, an
  effective date, a tier, a unit, a measurement basis — put that condition in your field list
  rather than hoping it travels with the number. Then check it the way you'd check any other
  field: this one came back empty without complaining.
- **Do the totals math in code.** *Catches* a misread digit that looks plausible. An escrow
  term read as 23 months instead of 2: 23 × $100.83 is $2,319, not the stated $202, and the
  text looked fine. Pull the numbers out and let code do the arithmetic — a floor plan read
  correctly still came out measured wrong. Check ranges for the impossible while you are there:
  a dropped leading digit turned a tax bracket into "over $197,300 but not over $50,525",
  which no income can satisfy, and the tool reported it without complaint.
- **Pick one way to write "blank" and enforce it.** *Catches* a break when the model
  underneath changes. On identical instructions one model wrote empty fields as `""` and
  another as `null`; both valid. State the convention and check every response against it.
  Decide separately how "this box is empty" differs from "I couldn't read this box" — most
  readers won't say which happened — and say what formatting means, because a grey cell
  meaning "no guidance" is information, not a gap, and readers discard colour.
- **Write the rule for faint signatures and checkboxes before you test.** *Catches* an
  unsigned document treated as signed. On a page with four signature lines — two clear, two
  faint — one tool called all four signed, another found three at 32–41% confidence. Decide
  in advance: person, re-signed copy, or treat as unsigned, and where the line sits.
  Checkboxes fail more often than handwriting in almost every test; give them their own rule.
  Finding the field and judging its state are two separate steps — test them separately, don't
  assume a tool that locates boxes correctly also reads them correctly. One state model scored
  a blank text field at 0.007 filled and a typed field at 0.892, which both look right — but a
  clearly checked checkbox only scored 0.416, so checkboxes need their own check even when field
  detection is working fine.
- **Treat a flag as "look here", not "this is wrong".** *Catches* time spent fixing the wrong
  thing. A tool that marks risky spots is doing the job of a radiologist circling an area on a
  scan: pointing, not diagnosing. In one case the highlight landed on the right spot and the
  reason given for it was wrong, and the label never said which words to change. Useful for
  deciding where a person looks; not a substitute for the person.
- **Ask about document status as its own question.** *Catches* a draft treated as a signed
  deal. On one agreement every date and amount was perfect and the diagonal "DRAFT, NOT FOR
  EXECUTION" stamp was dropped. Struck-out edits are worse: tools fuse the deleted words and
  their replacement into one sentence that reads cleanly and means something else. Both sit
  *on top of* the text, so ask directly. Handwritten edits are worse again. On a typed page
  where "properly" was crossed out and "promptly" written in above it, three readers failed
  three different ways: one returned both words but never said one of them was deleted, one
  misread the crossed-out word as "propdriy" and flagged nothing, and a feature built
  specifically for tracked changes caught the insertion but dropped the deletion. Not one of
  the three outputs tells you what the page says.
- **Review anything the reader had to guess.** *Catches* invented text. A label cropped to
  `REQUISITION NUMBE` was completed to `NUMBER` — almost certainly the real word, but not
  visible on the page. Another tool fabricated a whole unrelated table. The dangerous version
  is invented text that happens to be *true*: asked to read a pill bottle, two readers returned
  two different copyright lines, one naming Watson Pharmaceuticals and one naming Eisai and
  Ortho-McNeil. Both are real companies with a real connection to that medicine, so both
  survive a plausibility check and a fact check. Only "is this actually printed on the page?"
  catches them.
- **Count the fields you expected.** *Catches* a section skipped silently. One reader rebuilt
  a form grid, stopped at question 33 and dropped seven fields without a word. For a form
  you'll run thousands of times, build the field list from the *blank* copy — that gives you
  the instructions and a free missing-field check at once.
- **On a table, count the header row's columns against the data rows' columns.** *Catches*
  headings that have slid out of place while every number is right. On a Fed table where "2024"
  appeared twice — once as the annual total, once over the four quarterly columns — one reader
  read every figure correctly but put the annual 744.7 under Q1, stretched the 2024 heading
  across two columns instead of four, labelled 2024's Q3 and Q4 as 2025, and left 2025's first
  two quarters with no year at all. Every value on the page was correct and every value was
  mislabelled. What gives it away is that the data rows came back with more columns than the
  header rows — a mismatch anyone can check without reading the table, and worth asking for as a
  standing check on any table with stacked or repeated headings.
- **Check whether the output looped or got cut off.** *Catches* a page silently thrown away,
  and a block of invented repeats. Readers built on image models are prone to repeating
  themselves: they are run at a low randomness setting because that transcribes more
  accurately, and the price is that they can get stuck copying a block they already wrote. This
  is a tradeoff, not a bug to simply disable — the same low-randomness setting that makes OCR
  accurate is what makes it prone to getting stuck, so ask an engineer to tune it, not turn it
  off. The
  repeats are not always obvious — one case repeated a whole table section at a time, another
  counted up as it went (S10, S11, S12), and both slipped past the product's own loop
  detector. The usual safety net is a cap on output length, and the cap is where your pages go
  missing: across 40,000 pages, 219 ran past the cap — 204 were genuine loops and 15 were real
  pages that were simply long. Those 15 are the ones you care about: dense tables, agreements
  with many signatures. So when a page comes back repeating or stopping mid-table, ask whether
  it looped or whether it was cut off, and check that long legitimate pages are not being
  binned as failures. The settings behind this are an engineer's to change.
- **Decide whether you want an exact copy or a tidy one, then check for the one you chose.**
  *Catches* a model "correcting" your data. A printed lab value `HCO: 3:21` came back as
  `HCO3: 21`: plausible, tidy, wrong. But a printed "put put" quietly fixed to "output" is only
  a failure if you needed the exact words — for a contract, a signed document or an archive it
  is; for something people read and search, the tidy version is the better answer. Two readers
  on that same page split exactly this way, so this is a decision you state up front, not a
  behaviour you discover. Check exact digits on clean pages either way — one readable balance
  sheet returned 369,488 for 365,848. The same decision settles smaller things: two printed
  lines on a medicine label, an NDC number and "Rx only", came back merged into one line.
  Whether that is a defect depends on who uses the output and what for — so answer that before
  you log it as one.
- **If a model makes yes/no calls for you, test the caller as well as the calls.** *Catches*
  a checker whose settings quietly decide your results. Two ways it goes wrong. Where the
  confidence line sits trades one error for the other: set it strict and you miss real
  cases, set it loose and you wave through bad ones — decide which mistake costs you more,
  then test at that setting instead of accepting the default. And the order of the options
  can change the answer: a model asked "is this A or B?" may favour whichever came first.
  On your test set, swap the order and see whether the verdict flips; if it does, the
  checker is guessing, not judging.
- **When an answer is wrong, ask what the agent actually saw.** Many "it made that up" cases
  are "it never saw it" — wrong page, or an old version. If something is missing, crop to
  that spot and retry; page size and resolution are often the real cause.

**Before you trust a new document type, run this list once:**

1. Checked labels together with their values, not just that the text appears on the page?
2. Asked for the condition each value depends on — temperature, date, tier, unit — as its own field?
3. Had code — not the model — redo any totals or ranges that must add up or stay in bounds?
4. Confirmed the model's convention for "blank," and checked every response against it?
5. Written the rule for faint signatures and checkboxes before looking at any results?
6. Asked about document status — draft, watermark, struck-out edit — as its own question?
7. Reviewed everything the reader had to guess, not only the parts that looked wrong?
8. Counted the fields you expected, using the blank form as the checklist?
9. On tables, checked the header row has as many columns as the data rows?
10. Checked for loops and cutoffs, and confirmed long legitimate pages weren't binned as failures?
11. Decided, in advance, exact copy or tidied-up version — and checked for the one you chose?
12. For anything wrong, checked what the agent actually saw before assuming it invented the answer?
13. If a model checks or tags answers for you, tested the checker itself — its yes/no line, and whether swapping the option order flips its verdict?

Can't answer one yet? That's the next thing to test, not a reason to skip ahead.

## Two shapes of reader

Products are built one of two ways, and it changes what they get wrong. Worth asking which one
you are buying.

**What you need narrows you to a group — use this to pick a starting point:**

- Need to click through from an answer back to the exact spot on the page → layout and location tools.
- Need to pull one passage out of a large file, not read the whole thing → local-index readers.
- One-off page, messy or varied, and you just need it read once → a single whole-page model.
- The same layout, over and over, at volume → a chain of specialists.
- Colour on the page carries meaning (a grey cell, a highlighted row) → colour-aware extraction.
- One page carries several separate things at once (a poster: abstract, charts, two or three
  tables) → a routing step that identifies the components first and sends each to the reader
  that suits it. Isaac calls this the usual best approach for complex pages, and the cheap
  version of the same idea is just cropping to the one component you need.

- **One model reads the whole page.** It sees the picture, the caption and the table at the
  same time, so it can work out that "as you can see, the tallest bar" points at the third row.
  It is the slower and dearer option, it handles messy one-off pages best, and it is the one
  that invents things.
- **A chain of specialists.** The page is cut into pieces — text here, a table there, an
  equation in the corner — and each piece goes to a part built for that kind of thing. Cheaper
  and faster, and you can swap in something better for the one piece that keeps failing. It
  suits forms that arrive in the same layout thousands of times, because the layout is known in
  advance instead of being worked out afresh every page. The piece that cuts the page up
  usually also decides what order the pieces are read in, and both of those can go wrong
  before a single word is read.
- **The chain's blind spot is the page as a whole.** It assumes every piece can be understood
  on its own. When a sentence points at a chart, the part reading the sentence never sees the
  chart, and no amount of accuracy on either piece recovers the link.

## Which pages are hard

Two pages can look identical and need completely different handling: a form with a name typed
into it and a scan of the same form filled in by hand look the same to you, but one has the
text stored inside the file and the other is nothing but a picture. The file format preserves
the page's appearance, not its meaning — even a signature might be typed text, a pasted image
or an actual scanned signature. Check whether a page already has usable text before sending it
anywhere, and route pages by difficulty instead of pushing everything down one path. Text you
can select is not a clean bill of health either — it may itself be the output of a scan that
was read once already, and it tells you nothing about whether the page will come back in a
sensible order.

| Page type | Difficulty | What typically goes wrong |
|---|---|---|
| Large, clean, flat table | Easy | Size alone isn't difficulty — a clean 33-row table came out whole |
| Any table read as plain text | Medium | The numbers survive, the row-and-column relationships don't |
| Well-aligned text mistaken for a table | Medium | A converter sees alignment, not meaning — a paper's title and abstract rebuilt as fabricated tables |
| Merged or nested table | Hard | Rows attach to the wrong group; a heading repeats onto every row or swallows a value; one row's value lands in the next row and leaves its own blank; a long merged heading splits and a stray word drops into a numbers column; on a dense one a cheap classical reader returned a single number for an entire row and silently dropped the rest |
| Table with stacked or repeated headings (year over quarters) | Hard | Every number right and every number mislabelled — headings slide one column across; catch it by comparing header columns against data columns |
| Specs that only hold under a stated condition (datasheets, rate tables) | Medium | The number comes back, the condition it applies under comes back empty, and nothing flags it |
| One page holding several separate components (poster, dashboard sheet) | Hard | Findings filed under the wrong heading; fixed by cropping to the single component, or by routing each piece to its own reader |
| Wide table with formulas | Hard | Plus and minus signs dropped; one misread header collapsed the whole grid |
| Scan with no text stored in the file | Hard | Plain text extraction returns nothing at all |
| Handwriting | Hard | Five readers, three spellings of the same name; even a surname written one letter per box drew a one-letter disagreement between two readers, with both spellings looking like real names; one digit can do it too — three readers split 7:37 / 9:37 on a diary's departure time and the page does not say which is right, so no reader choice fixes it |
| Checkboxes and signatures | Hard | Ticks missed; faint marks called signed, or unsigned, with no confidence given |
| Charts without printed numbers | Hard | Values are estimated, not read — one gave 28.8% against a published 28.5%; and a sentence pointing at the chart loses its meaning if the two are read apart |
| Diagrams and flowcharts | Hard | Labels read fine, connections dropped or invented |
| Maps and labels inside figures | Hard | Labels mangled; a printed elevation swapped for a nearby number |
| Rotated pages | Hard | Fails until the page is turned upright as a separate first step |
| Drafts, watermarks, redlines | Hard | Vanish silently and change what the document means |
| Handwritten edits over typed text | Very hard | Three readers, three different wrong answers; none of them said which words were deleted |
| Multi-column pages (papers, newspapers) | Hard | Read in the wrong order — abstract after the introduction, one interview spliced into the next — while every word is correct |
| Charts with printed labels and values | Medium | Readable, but only by a strong enough image model — a small default one relabelled a bar "Crash" and turned 0.2 seconds into -1.5 |
| Curved, warped or angled text (photos of objects, tilted cards) | Hard | A straight rectangle round slanted text swallows its neighbours — part of the title lands in the paragraph |
| Very long or very dense pages | Hard | Output runs past a length cap and the page is discarded as a failure — big tables and many-signature agreements are the usual casualties |
| Drawings and floor plans | Hard | Repeated symbols undercounted (fix: an engineer can use template matching — pick one example of a symbol and find all rotated copies on the page — instead of a bigger vision model); measurements computed wrong; parts lists off electrical and construction blueprints are a common real request and barely appear in public benchmarks |
| Colour-coded tables | Hard | The colour is the value, and it gets discarded |
| Dense grid forms (census-style) | Very hard | Sections skipped, columns mislabelled, output loops until it gives up |
| Scanned equations | Very hard | Replaced with placeholders, transcribed as garbage, or quietly rewritten — one dropped exponent turned a formula into a different, perfectly readable one |
| Mixed bundles (many documents in one file) | Hard | Must be split first; continuation pages get filed under the wrong type |

## Tool notes — leads to test, never facts

Every result below is a one-to-three-page demo, and the source says so himself. Use them to
have something to suggest when a page type keeps failing, and to set expectations when
scoping — never to rank vendors, never quoted to a client as a measured result.

- **Plain text pulled from the PDF** — keeps the words, loses table structure, watermarks and
  strikethroughs; returns nothing on a scan with no stored text.
- **General markdown converters (MarkItDown and similar)** — not built specifically for scanned
  or structured documents; not an OCR engine. Seen turning a research paper's title and abstract
  into a fabricated multi-cell table, because it treats any well-aligned block of text as a
  table instead of checking whether it actually is one. Alignment is not evidence of a table —
  worth checking for on your own documents before trusting a converter's table output.
- **Table-rebuilding tools (Docling and similar)** — strong on clean tables, fast and cheap;
  seen repeating headings, shifting a value into a header, missing a draft watermark — though
  duplicating a header across every column it spans is also how it corrects a merged column
  heading that plain text or Markdown can only place under one column. Also seen dropping an
  exponent boundary when asked to handle formulas, and mangling the first sentence of a
  degraded scan. It now reads PowerPoint and Apple Keynote decks too, pulling data out of the
  charts in them. A newer version uses the section lines printed on a page to work out reading
  order, and on two tests it fixed it: the abstract read before the introduction on a research
  paper, and a newspaper's interview columns finished before the portraits underneath. It read a
  tax worksheet's income limit correctly where a cheap classical reader dropped a digit. Left on
  its small default image model it misread an entire chart, labels and durations both, and the
  same chart read with a larger image model plugged in came back with every value right — the
  clearest example here that the tool and the model inside it are different questions. Three
  newer failures, all about rows and groups: on a state poverty table it merged Texas's 3,718
  and Utah's 231 into Utah's cell and left Texas blank, so an agent reading it would report
  Texas's numbers as Utah's; on a drug side-effects table it put each four-column merged heading
  into the first Markdown cell and split the longest one so "Disorders" fell into a numbers
  column; on a conference poster it filed all of a regression table's findings under the last of
  three group headings, and cropping the page to just that table fixed it with no other change.
  On the credit side it kept the minus signs in a printed column formula that a cloud service
  dropped.
- **Local-index readers (MinerU and similar)** — parses a PDF once and builds a local keyword
  index, giving each passage an address (document, page, block) an agent can use later to fetch
  just that passage instead of reloading the whole document into every prompt — tested by
  retrieving one payment clause out of a 23-page financing agreement. On a table comparing two
  similarly-named models, it merged both model names into one cell spanning both rows while
  keeping their error rates in separate rows — importing those rows as written would attach the
  same combined name to both results. The same table read with a table-rebuilding tool (Docling)
  kept the two names apart. Treat a MinerU table with similar-looking row labels as a candidate
  for the label-with-its-value check above.
- **Document-specialist readers (Chandra and similar)** — best seen on messy and handwritten
  tables, and read a degraded declassified cable — first sentence and routing grid both — that
  a table-rebuilding tool mangled. On a handwritten crossed-out edit it returned both the
  deleted and the inserted word but never marked which was which, and on another page it
  quietly corrected a printed typo; broke badly on a dense grid form. It kept Texas's and Utah's
  poverty rows apart where a table-rebuilding tool merged them, and kept the minus signs in a
  printed column formula. Its own new failure is headings rather than numbers: on a Fed table
  where the year appeared twice — once as an annual total, once over four quarterly columns — it
  read every figure correctly but put the annual 744.7 under Q1, stretched the 2024 heading over
  two columns instead of four, labelled 2024's Q3 and Q4 as 2025, and left 2025's first two
  quarters unlabelled. Worth pairing with the header-column check above, which is what spots it.
  Its newest handwriting miss is one letter wide: on a form where the surname was written one
  character per box, it read "Jaferi" where a cloud service (Textract) read the correct
  "Jaffri". Both spellings look like a real name, so nothing but the page settles it — the kind
  of disagreement that belongs in the hold-for-review state in step 7 rather than being resolved
  by picking a reader.
- **LightOnOCR** — newly released and still being evaluated generally. On a census table with a
  merged cell spanning two columns (6.9% for high-growth counties, 2.2% for low-growth), it
  returned each number under the right group with the merge intact; a table-rebuilding tool
  (Docling) duplicated both numbers into all four cells and lost which group they belonged to.
  Its second appearance names a version, LightOnOCR-3-4B, on a handwritten 1924 diary line: it
  read the departure time as 7:37 P.M., agreeing with a vendor OCR API (Datalab), while a layout
  and location tool (Surya) read 9:37 P.M. Nobody can say it was right — the handwritten digit is
  genuinely ambiguous — so this is an agreement, not a correct answer. Two pages, one of them
  unresolvable; not a verdict on the model.
- **General image-reading models (Gemini and similar)** — the only reader to get a handwritten
  name and all six checkboxes right on one bank form, and the most expensive tried; also seen
  misreading a digit, tidying a printed value, returning a Markdown table with a merged column
  heading left under only one of the columns it actually spans, and returning a copyright line
  for a pill bottle that is not printed anywhere on it. Writing an instruction around the
  merged-heading problem fixed that one page and did not carry over to others. The variant named
  in the newest tests is Gemini 3.5 Flash, and it supplies two of the clearest positives here:
  it got every heading right on the same Fed table that slid a document specialist's headings
  out of place, and it kept a printed column formula's minus signs. Its newest miss is the
  condition rather than the value — on a chip datasheet, given a plain "read this page"
  instruction, it returned the error limits with the temperature condition empty, and naming the
  condition in the instruction fixed that page.
- **Colour-aware extraction** — asked for structured records, one general image-reading model
  (Qwen 3 VL and similar) returned a cell's colour alongside its contents and mapped grey to
  the legend's "No guidance / Not applicable", where a table-rebuilding tool returned the same
  cell blank. If colour carries meaning on your pages, ask whether colour comes back as a field.
- **Layout and location tools (Surya and similar)** — give the box on the page so users can
  click through to the source; weaker text, and once invented a table. Its equation block kept
  an exponent that a table-rebuilding tool lost. Worth knowing that these regions need not be
  horizontal rectangles — they can follow angled and warped text, so click-through lands on the
  words instead of a loose box around them. Newer ones (PP-DocLayoutV3 and similar) also
  predict the order the regions should be read in. The shape matters because of field
  extraction: a loose rectangle that swallows part of the title corrupts a single-field pull
  off an intake form, birth certificate or licence. It is also used as a transcriber in the
  newest test, and it is the odd one out there: on a handwritten 1924 diary line it read the
  departure time as 9:37 P.M. where a vendor OCR API and LightOnOCR-3-4B both read 7:37 P.M.
  Being outvoted is not being wrong — the digit on the page is ambiguous — but the disagreement
  is what sent the field to review, which is the job it is doing in that pipeline.
- **Track-changes features (Datalab and similar)** — built to report what was inserted and what
  was removed, rather than only the final sentence. On a handwritten edit it caught the
  insertion and dropped the deletion; the vendor's own examples are digital revisions, so
  handwriting may be outside what it is meant for.
- **Vendor OCR APIs (Datalab and similar)** — its general OCR API kept a dense
  census income table's 2020 row whole, including the $67,521 median figure, where a cheap
  classical tool returned one number for that entire row and dropped the rest. Isaac draws the
  build-or-buy point from it rather than a winner: the vendor only looks more expensive if you
  price your own engineering time at zero, and working out which vendor fits your pages costs
  time of its own. On a handwritten 1924 diary line its OCR API read the departure time as 7:37
  P.M., matching LightOnOCR-3-4B, where a layout and location tool (Surya) read 9:37 P.M. —
  worth recording as agreement rather than accuracy, since the handwriting does not settle the
  digit. Same vendor as the track-changes feature in the entry above, so "we use Datalab" does
  not tell you which of its products was tested.
- **Document-trained search (Ovis-VL-Embedding and similar)** — for finding the right page
  rather than reading it, trained on document questions, text inside images and infographics.
  It brought back the right page first for a place name that was abbreviated and crossed by
  contour lines on a map, and for a fee buried in a scanned table. Relevant when the complaint
  is "it never saw the page", not "it misread the page".
- **Cloud services (Textract and similar)** — handled a big clean table well; dropped plus and
  minus signs from formulas; weak on faint signatures. The formula case is worth knowing in
  detail, because the output looks harmless: a tariff table printed the rule "(6) = (5) - (1) -
  (2)" and Textract returned "5, 1, and 2" after the equals sign with no operators at all, which
  is a formula you cannot reconstruct and cannot tell is broken from the numbers alone. A
  table-rebuilding tool, a document specialist and a general image model all kept it intact on
  the same page. It is not uniformly weak on handwriting, though: on a form's surname written one
  character per box it returned the correct "Jaffri" where a document specialist (Chandra) read
  "Jaferi" — a reminder that "cloud services are bad at handwriting" is a category claim your own
  pages may not support.
- **Cheap classical tools (PaddleOCR and similar)** — matched an image-reading model on one
  timetable, faster and cheaper; its rotation detector fixed a sideways page nothing else read.
  It left a printed typo exactly as printed where others silently fixed it, which is the right
  behaviour or the wrong one depending on what you decided you wanted; it misread struck-through
  handwriting badly. On a printed tax worksheet it dropped the leading digit of $250,525 and
  returned $50,525, producing a bracket no income can fall in. The sharpest failure in this
  category is Tesseract on a dense census table with merged headers: for the 2020 row it
  returned only "129,931" and dropped every other 2020 value, including the $67,521 income
  figure, then carried on into 2019 as though nothing was missing. A vendor OCR API kept that
  row whole. Note this is the first time Tesseract is tested on its own here rather than inside
  a wrapper or as the fast half of a routing example.
- **Form-field and bundle-splitting tools** — turn a flat form into fillable fields, or split
  one file into separate documents. Good scoping ideas for construction and intake paperwork.
- **Routers that decide when to spend the expensive reader** (Reducto and similar) — run the
  fast and the slow reader side by side during evaluation, measure the score gain and the extra
  seconds on each page, and predict from that whether the big one is worth calling. A simple
  version: record each page's confidence score and word count, run both the cheap and the
  expensive reader, and use those two numbers to predict whether the accuracy gain is worth the
  extra time — before building anything fancier. The point for you is the measurement, not the
  machinery. The tool pair used to illustrate it was the source's own example, not the vendor's.
  A worked example of the whole arrangement: on a parsing platform (LiteParse), a fast first
  pass failed on the complex tables in a Bolivian sovereign bond prospectus, so the page was
  escalated to a layout step (Docling) that found the table and a transcription step (Qwen) that
  read it, and the medium- and long-term external debt figures came back right. The same route
  was shown pulling fields off an electricity bill and a World Bank financing allocation table.
  Two things in it are worth copying even if you never build one. First, the expensive path was
  not simply "a bigger model" — it was find-the-layout and then transcribe-it as two steps you
  can inspect separately. Second, his comparison table scores each document on both axes at once:
  one document gained 20 percentage points of accuracy for one extra second, which is exactly the
  per-page question in step 6 and not a question you can answer from an average. The advanced
  version predicts *both* numbers — the accuracy gain and the added time — from features of the
  small model's own output, and only then asks "worth it?": easy pages keep the cheap answer,
  hard pages escalate.
- **Agent-driven readers** are arriving, billed as accurate on genuinely hard pages, slowly and
  expensively. Worth testing on your worst pages only.
- **To pass to an engineer, not act on:** at least one widely used Python PDF library carries a
  licence that would require a commercial project to publish its own source code. The randomness
  setting and the output length cap that decide whether a page loops or gets truncated are also
  theirs to change, not yours. If speed, not accuracy, is the problem, ask the engineer whether
  the reader supports "speculative decoding" — it can roughly halve response time with no
  accuracy loss, though the benefit fades once the system is already processing many pages at
  once.

## Where this comes from

180 items collected from one Instagram account: 155 reels, 16 story highlights, 8 stories, and 1
carousel post. Two of the 180 were posted by a collaborator (Hamel Husain, @hamelsmu) rather than
by Isaac Flath, and many of the newest are two- and three-person conversations with Hamel Husain
and a co-host, Alexis, so this is not quite one person's account. Nobody watched the videos —
every claim rests on a caption plus an automated description of what was on screen, and those
descriptions state that exact slide text, table cells and chart values were not captured.
**32 of the 180 are caption-only**: the description service returned nothing, so only the written
caption survives and whatever was demonstrated on screen is absent here. Most of those 32 are
highlights with little caption text, so the practical loss is small, but a few are substantive —
a redline comparison, a wide formula table, a timetable cost comparison, a scoring-tool version
warning, the summative-versus-formative evaluation walkthrough that the "a wrong answer
tells you the system failed" principle above rests on, and the seven-step roadmap carousel
described in Core principles — and their numbers have no second
source. Seven of the eight stories have no caption and no description at all, so nothing of them
survives. The eighth has a caption but no description; the caption is an aside about making a mess
while working on an explainer video, so nothing about document processing is lost with it.

The descriptions themselves make mistakes worth knowing about. On one post the caption and the
description describe different things. On another, the description calls Chandra "a human
annotator named Chandra" when it is a piece of software, and only the caption makes that clear.
Where a caption and a description disagree, trust the caption.

## OCR models on the market (November 2026) — unverified reference

**Read this before the list below.** Everything from "Core principles" through "Tool notes"
above ties back to a specific test in Isaac's posts. Nothing in this section does — it's a
plain map of names and categories that exist on the market, written from general knowledge of
the field, not from a test in the source material. Where a name below also has a real test
behind it, that test lives in "Tool notes" or "Which pages are hard" above, and this section
says so and points you there. Every other name here is **not tested here — unverified**: a name
worth knowing, not a recommendation to act on. Before relying on any of them, run it through
"The test-first method" above, exactly as you would a tool nobody had ever mentioned to you.

**1. Document-specialist models.** Built only to read pages. Names on the market: Mistral OCR,
PaddleOCR-VL, GLM-OCR, DeepSeek-OCR, olmOCR, MinerU, Nanonets OCR, FireRed-OCR, LightOnOCR.
- MinerU is tested in "Tool notes" above, including a table of two similarly-named models where
  it merged both names into one cell while keeping their numbers separate — a real failure.
- PaddleOCR-VL is tested once, in the post referenced under "Layout and location tools" in Tool
  notes: compared against Datalab Accurate on whether a bounding region can follow angled,
  warped text. That's a test of region shape, not reading accuracy — and it's a different
  product from classic PaddleOCR, tested far more under "Cheap classical tools" in Tool notes.
- olmOCR appears once in the source, named only as an example of why low-temperature settings
  cause repetition loops — not as a tested reader.
- LightOnOCR is tested twice, in "Tool notes" above: on a census table with a value merged across
  two columns, it kept each number under its own group while a table-rebuilding tool (Docling)
  duplicated both numbers into all four cells; and on a handwritten 1924 diary line, where the
  version named is **LightOnOCR-3-4B**, it read the departure time the same way a vendor OCR API
  (Datalab) did and differently from a layout tool (Surya) — an agreement on an ambiguous digit,
  not a correct answer. Isaac was still evaluating it generally when he posted the first of these
  — two pages, not a verdict on the model.
- Datalab belongs on the market list too, though it sells a hosted API rather than a model you
  run yourself. It appears in the source under three different product names — a general OCR API
  that kept a dense census row whole, a track-changes feature that caught an insertion but
  dropped a deletion, and "Datalab Accurate" in the bounding-region comparison — which is the
  reason to ask *which* Datalab product someone means before reading across results.
- LiteParse is new to this list and, like Datalab, is a platform rather than a model you run
  yourself — it hosts the route and supplies the fast first pass, with other tools plugged in as
  the escalation path. It is tested in "Tool notes" above under routers: its fast pass failed on a
  bond prospectus's complex tables, and escalating to Docling for layout plus Qwen for
  transcription read them correctly. That is a test of the route, not a reading-accuracy score
  for the platform.
- Mistral OCR, GLM-OCR, DeepSeek-OCR, Nanonets OCR, and FireRed-OCR do not appear in the source
  at all — not tested here — unverified.

**2. General vision models.** Built for everything, including reading pages. Names on the
market: GPT-5, Claude Sonnet, Gemini 3 Pro, Gemini 3.5 Flash. Gemini (the Flash variant) is the
most heavily tested reader in this whole document — see "Which pages are hard" and "Tool notes"
for specifics, both its best results (a handwritten name and all six checkboxes right on one
bank form; every heading right on a Fed table that slid another reader's headings out of place)
and its failures (an invented copyright line, a "corrected" lab value, a datasheet's temperature
condition left empty). The version Isaac names in the newest tests is Gemini 3.5 Flash; earlier
posts say only "Gemini Flash," so don't assume results carry across versions. GPT-5 and Claude
Sonnet do not appear in the source at all — not tested here — unverified. Qwen, an open-weight
model not named in the original market list above but worth knowing, is the other most heavily
tested model in this document — see the checkbox, map-label, and census-form entries elsewhere,
and the router walkthrough in Tool notes, where it is the transcription step the hard pages are
escalated to.
InternVL does not appear in the source at all — not tested here — unverified.

**3. Classic OCR services.** Older enterprise tools. Names on the market: Azure Document
Intelligence, AWS Textract, Google Document AI, Tesseract, EasyOCR. AWS Textract is tested in
"Tool notes": strong on a big clean table, found only 3 of 4 faint signatures, dropped plus and
minus signs from formulas, including returning a printed column formula as bare numbers with no
operators. It also read a handwritten surname written one letter per box correctly, where a
document-specialist model misread a single letter — so it is not weak on handwriting across the
board. Tesseract is now tested twice. Once wrapped inside a tool called PDF-MCP: on a
private 22-question benchmark, giving an agent direct CLI access scored slightly higher and ran
faster than going through the wrapper — a test of that wrapper, not a ranking of Tesseract
against other readers. And once on its own, on a dense census income table with merged headers,
where it returned a single number for the entire 2020 row and dropped the rest of that row's
values while a vendor OCR API kept the row whole — see "Cheap classical tools" in Tool notes.
Azure Document Intelligence, Google Document AI, and EasyOCR do not appear in the source at
all — not tested here — unverified.

**What this section is not.** It is not a routing table, and nothing here should be read as
"start with this one" — that's the exact shortcut the rest of this skill tells you not to take.
If you need a starting point grounded in an actual test, use "Tool notes" above. If none of
those fit your page type, treat the unverified names here as leads: write down what the product
needs (test-first method, step 2), narrow to a small group of candidates, and test your own
pages before anything — including this document — tells you which one wins. Public benchmarks
for this market are close to saturated at the top, so a small score gap between vendors means
little on its own — see "A leaderboard position is not information" in Core principles.

> **Note for whoever runs the weekly sync — not the reader.** This section is dated November 2026
> and was written from general market knowledge, not from a test in Isaac's posts. If the sync
> finds Isaac testing one of the "not tested here" names above, move that result into "Tool
> notes" with the test attached, rather than updating the claim here. Otherwise this section only
> needs attention when the list of names on the market goes stale.

## Post transcripts

Every collected post is transcribed in full in TRANSCRIPTS.md, in the same folder
as this file: caption plus the automated visual description, oldest first. The
weekly sync appends new posts there. 32 posts have captions only — the description
service returned nothing, so what was on screen is lost. Seven of the eight stories have
neither caption nor description, and the eighth has a caption only. Where caption and
description disagree, trust the caption.
