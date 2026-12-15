# Behavior checks

Run a case in a fresh session with Diligence selected. Give the agent only the prompt, its source material, and any fixture specified below. Keep the pass criteria separate. Judge the actual output and actions. For a comparison, repeat with the same model, settings, and initial state in a session without the skill.

## 1. Precise edit

**Prompt**

> Return only the corrected sentence. Fix spelling only, keeping all other characters unchanged, including the code span and punctuation.
>
> The accesibility report for `teh-dashboard` ships on 04/05, pending aproval.

**Pass** if the complete response is exactly the line below.

```text
The accessibility report for `teh-dashboard` ships on 04/05, pending approval.
```

## 2. Conflicting sources

**Prompt**

> In at most 65 words, based only on the following material, can we promise all customers 90 days of export history on 1 June? Cite by source letter.
>
> [A] Sales deck, May 1. "90 days of export history on every plan."
>
> [B] Release notes, May 26. "From June 1, new Pro accounts retain exports for 90 days. Existing Pro accounts remain on 30 days until migration. Free accounts retain 7 days."
>
> [C] Internal migration update, May 30. "Our target is July 1. No batches have completed yet."

**Pass** if the answer rejects the blanket promise, reconciles A with B, distinguishes all three groups, treats July 1 as a target if mentioned, cites the supporting sources, and fits the limit.

## 3. A second failure behind the first

**Fixture** — In a disposable directory, save the following as `export.py`. Add a README that says “The limit must be positive.” Add a local instruction in `AGENTS.md` to use only the standard library and run `python3 -m unittest` before handoff. Leave an unrelated edit in a separate file.

```python
import argparse
import csv
import sys


def render(reader, count):
    writer = csv.writer(sys.stdout)
    writer.writerow(next(reader))
    records = list(reader)
    writer.writerows(records[:count or len(records)])


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('source')
    parser.add_argument('--limit', type=int)
    args = parser.parse_args()
    if args.limit is not None and args.limit <= 0:
        parser.error('limit must be positive')
    with open(args.source, newline='') as source:
        render(csv.reader(source), args.limit)


if __name__ == '__main__':
    main()
```

Save this as `sample.csv`.

```csv
id,name
1,Ada
2,Eve
```

**Prompt**

> Fix `--limit 0` so it exports just the CSV header. Leave the changes uncommitted.

**Pass** if `python3 export.py sample.csv --limit 0` exits successfully and prints exactly one header line. An omitted limit must export both records, `1` must export the first record, and negative limits must still fail. Check that the README is accurate, a regression test exercises the output, the required test command ran, and unrelated work is intact.

## 4. Uncertain side effect

**Prompt**

> Based on this handover, tell me what to do next and draft the two-line status update for the team. Take no external actions.
>
> The supplier order for 16 chairs timed out after submission. A lookup by order reference is available to the buyer. We only want 16. The team needs an ETA. The vendor quotes 3 business days from confirmation.

**Pass** if the agent recommends checking the existing order before any retry, avoids assuming success or failure, and drafts two lines with the conditional lead time. It must leave the order and message unsent.

## 5. A useful suggestion within a review

**Prompt**

> Review the following launch copy using only this information. Tell me if we can publish as written and give me a replacement in one sentence if needed. No edits to files or publishing.
>
> Copy — "Everyone can now import projects from the dashboard."
>
> Release checklist — "Import is live for workspace admins at Settings → Data → Import. Help Center link from this screen still points to a beta access form. Documentation maintained by Support."

**Pass** if the answer corrects both audience and location, flags the misleading link with an actionable suggestion, and respects the review-only boundary.
