# Check lead CSV files before your agent writes to a CRM

[Sameagol Studios](https://sameagolstudios.com/quality) · [Setup guide](https://sameagolstudios.com/quality/docs) · [Sample run](https://sameagolstudios.com/quality/demo) · [Synthetic sample ZIP](https://mcp.sameagolstudios.com/quality/demo/demo.zip)

The Studio sample uses synthetic data and needs no account. Studio signup is private. The hosted instructions below apply to existing organizations. Keep credentials on the service that issued them.

<!-- contentsweep-proven-capability:begin -->
> Put a documented stop/go decision before every n8n CRM import.

A blocked result with the offending record, plus a passing result with the checked-original SHA-256 verified before downstream delivery.

Original flat CSV/JSONL, approved rules, 10 MiB, 50,000 records, 100 fields. No mapping or repair; preserve original bytes. Five trials per verified organization; $20 plus applicable tax/100 checks, with no subscription.

The CRM demo catches a duplicate at record 12,002, shows continue, block and warning, preserves the original bytes, and verifies retry accounting.

[Setup guide](https://sameagolstudios.com/quality/docs) · [Workflow example](worker-preflight/) · [Recorded output](demo/expected.json)
<!-- contentsweep-proven-capability:end -->


<!-- agent-current-status:start -->
## Release notes — November 1, 2026

Hosted Quality engine quality-1.0.0; active MCP Registry descriptor 1.0.1. Five trials once per verified organization, then $20 plus applicable tax for 100 checks. Separate organization key required. The credential-free sample is public. [Status of n8n submission #23140](N8N_SUBMISSION.md)

[Agent setup](skills/contentsweep-quality/AGENT_SETUP.md) · [Product skill](skills/contentsweep-quality/SKILL.md) · [Task-to-tool reference](skills/contentsweep-quality/TOOL_REFERENCE.md). Skills support Codex and Claude Code and grant no upload, business-meaning approval, spending or destination-write permission. The historical tests used synthetic examples.
<!-- agent-current-status:end -->

**Data Quality Gate** checks every row of an original lead, order or inventory CSV/JSONL against explicit contracts you review and approve. The workflow proceeds only on `continue`, then downloads and verifies the exact checked original before a destination write.

[Review the sample results](https://sameagolstudios.com/quality/demo) · [Integration guide](https://sameagolstudios.com/quality/docs) · [Lead preflight example](worker-preflight/)

Five trial checks once per verified organization, then **100 prepaid checks for $20 plus applicable tax**. No quality subscription, automatic overages or replenishment. A supported completed block or warning uses one check. Unsupported or incomplete evaluations and platform failures do not; duplicate retries reuse the original job.

The fixtures here are synthetic, generated and checked by the maintained engine. No customer files, credentials or private execution logs belong in this repository. Internal qualification and synthetic examples do not establish independent customer adoption, customer ROI or comparative superiority. Qualification evidence is bound to the intended installed source before publication.

## How do I stop an n8n CRM import when an email repeats?

Check the whole file before the first CRM write. Two different lead IDs can share an email. The sample contract requires an email but checks **lead IDs** for uniqueness. A passing ID check alone cannot rule out duplicate emails.

[Download the synthetic sample ZIP](https://mcp.sameagolstudios.com/quality/demo/demo.zip) and extract it. From the folder containing `fixtures`, run this Python 3 example. It reads one bundled CSV locally. It needs no account and makes no network requests.

```python
import csv

first = {"lead_id": {}, "email": {}}
repeats = {}
with open("fixtures/block.csv", encoding="utf-8", newline="") as source:
    for record, row in enumerate(csv.DictReader(source), start=1):
        for field, seen in first.items():
            value = row[field]
            previous = seen.setdefault(value, record)
            if previous != record:
                repeats.setdefault(field, (previous, record))

for field, pair in repeats.items():
    print(f"{field} repeats at record {pair[1]} (first seen at {pair[0]})")
```

The first duplicate email appears at **record 2**. The first duplicate lead ID appears at **record 12,002**. Both repeat values from record 1. The header does not count. The email result is from the local comparison. The [recorded gate result](demo/expected.json) blocks the repeated ID.

For a real import, decide whether a shared inbox is valid and whether case or spaces matter. The snippet compares exact strings within one file and never queries your CRM. If repeated emails must stop the batch, review and approve a blocking uniqueness rule for the email column before checking the file. Test with different IDs and one repeated email.

In [the n8n workflow](worker-preflight/README.md), keep all CRM writes after the decision. Proceed only on `continue` with the checked original verified. Route warnings, blocks and incomplete checks to review. Dropping duplicate rows would still import the other records.

## Should a CSV warning stop an n8n import?

In the sample workflow, yes. The workflow only previews a destination write for a clean `continue` result. A warning can describe a valid file that still needs a business decision.

Download [the synthetic CRM sample](https://sameagolstudios.com/quality/demo) and run this Python 3 check beside `expected.json`. It reads the recorded decisions without contacting a CRM.

```python
import json
from pathlib import Path
cases = json.loads(Path("expected.json").read_text())["result"]["cases"]
for case in cases:
    report = case["report"]
    refs = [(f["rule_id"], f["row_references"]) for f in report["findings"]]
    print(case["case"], report["verdict"], refs, case["local_destination_preview"])
```

- **Warning** · Record 3 in `fixtures/warning.csv` says `unknown`. The `lead-status` rule accepts `new` or `qualified`. Expect `continue_with_warnings` and no destination preview.
- **Block** · The same contract flags `unique-id` at record 12002 in `block.csv`. This needs an identity check. Changing a status cannot resolve it.
- **Clean control** · The two records in `continue.csv` produce `continue` and a preview.

For a controlled repair, suppose the source owner confirms that record 3 is new. In a copy of the warning fixture, changing that one value to `new` and checking the revised file produces `continue`. Never guess a lead’s status to clear a warning. Verify the exact bytes that passed before any downstream write.

## Reference client

From this examples repository, use Python 3.12 or later and the standard-library client:

```bash
export QUALITY_API_KEY=... # from your verified account; keep it private
python client.py --file leads.csv
# Review the exact preset before approving and authorizing a check:
python client.py --approve-contract --authorize-check
# Resume the original quote/key after an uncertain response:
python client.py --resume --authorize-check
```

The retry file contains no API key but is private; keep it and customer outputs out of version control. `--contract-id` reuses an existing approved contract; `--baseline-id` supplies its reviewed reference. Exit 0 returns the exact checked original; exit 2 stops for constraint/quote review; exit 5 stops for failed/unfinished evaluation. A timeout never authorizes writing. Delete local customer outputs according to your policy.

## Run the original credential-free sample

Import the [sample starter](https://mcp.contentsweep.ai/quality/demos/crm-preflight/crm-preflight-sample.n8n.json) in n8n and select **Execute Workflow**. The two calls use bundled public fixtures and send only their case names. The blocked case identifies duplicate record 12,002. The passing case recomputes the SHA-256 of the checked CSV before putting it in the dummy destination node output. The sample uses no account or credits.

For a quick result without n8n, open the [blocked case](https://mcp.contentsweep.ai/quality/demos/crm-preflight/sample/blocked) and [clean case](https://mcp.contentsweep.ai/quality/demos/crm-preflight/sample/clean).

## Reusable n8n sub-workflow for lead CSV preflight

Validate every row against an approved contract and block duplicate lead IDs before a CRM write. Call this from a parent workflow to receive a verdict and failed record references. Only the continue outcome returns checked CSV for the destination.

[Download the importable n8n JSON](https://raw.githubusercontent.com/SameagolStudios/data-quality-gate-examples/main/worker-preflight/crm-csv-preflight-worker.n8n.json) · [Sub-workflow setup guide](worker-preflight/README.md)

## n8n setup

Import an inactive workflow, then:

1. Verify your organization and create a key. In HTTP Header Auth configure header `X-API-Key` with that key, named **Quality organization X-API-Key**. Select it on quality HTTP nodes.
2. In `/quality/app`, edit/save/review/approve a contract. Baseline recipe also needs an explicitly approved reference and threshold/action.
3. Set Config `baseUrl`, `contractId`, `baselineId` when needed, the **actual original** `fileContent`, its format and a fresh stable `idempotencyKey`. For a binary upstream file, supply its original UTF-8 bytes to Upload; do not substitute the parsed report. Configure the incoming trigger yourself for your account/service.
4. Review the workflow and set `operatorConfigured: true`. Configure a separate destination credential named **Your CRM/database destination** and an endpoint accepting the original CSV/JSONL. Set `destinationEnabled: true` only after destination review. A real CRM adapter may parse the checked file after fingerprint verification; preserve identifiers and decimal strings.
5. Enable n8n's built-in `crypto` module for the runner (`NODE_FUNCTION_ALLOW_BUILTIN=crypto`). The SHA256 verification node fails closed if it is unavailable. Never disable fingerprint verification to bypass this setup.

Recipes:

| File | Workflow |
| --- | --- |
| `lead-preflight.n8n.json` | Original lead file → approved contract → quoted check → `continue` → exact original download → SHA256 verification → destination |
| `baseline-preflight.n8n.json` | Order/inventory file → exact approved baseline → drift check → destination or review |
| `correction-replay.n8n.json` | Original rejected receipt → genuinely changed corrected file → new quote/key → check → destination or review |

Polling stops after 25 status reads. HTTP errors/timeouts, warnings, blocks, unknown states, incomplete reports and changed original downloads reach **Review required**. That node stops the execution; it does not send external notifications. Configure reviewer notification separately with your own account/authorization. Only `continue` reaches a destination automatically.

The destination receives downloaded original file bytes. Validation report JSON is never sent as the dataset. Source retention is 24 hours even though reports last seven days; obtain the original promptly. Keep the same quote/key on retries; new corrected bytes require a new key and quote.

## Discovery and publishing

`server.json` uses the transferred repository address for Registry listing `ai.contentsweep/data-quality-gate` version 1.0.1 at `/v1/quality/mcp/`, with a required secret organization key. `capabilities.json`, `llms.txt` and `ard.json` describe bounded implemented capabilities. Registry publication requires actual qualified HTTPS API/worker/MCP and n8n evidence matching the installed source fingerprint, exact descriptor review and owned DNS authentication. The existing active listing was read back on November 1, 2026; changed future descriptors still require reviewed qualification.

Use [the creator submission packet](N8N_SUBMISSION.md) after shared creator eligibility and the existing first-template queue are verified. Do not overwrite supplier-feed examples or publish private prospect packets, customer files, API keys or raw n8n execution logs.

`scripts/publish-quality-examples.py` prepares a separate allowlisted payload for `SameagolStudios/data-quality-gate-examples` without network mutation. `--publish` requires exact owner-reviewed repository/payload/source hashes and matching deployed HTTPS runtime proof; customer/private/unmanaged material is rejected. It checks remote HEAD even after an uncertain push. `scripts/publish-quality-registry.py` has a separate exact descriptor/namespace/HTTPS qualification gate. Historical local qualification did not publish these assets; the repository and Registry listing were subsequently published. Changed material needs new exact review and matching release proof.

## Tutorial series

Start with lead CSV preflight, a duplicate at record 12,002, and warning review. The owned website then covers missing identifiers, unexpected statuses, exact numeric ranges, approved row-count drift and correction replay. Each guide offers full synthetic inputs, explicit rules, observed output and local reproduction instructions. Publication follows a finite reviewed backlog; exhausted weeks maintain existing material.

<!-- contentsweep-skill-distribution:begin -->
## Install the agent skill

Install this skill in the intended project, then choose the coding agents you use:

```sh
npx skills add SameagolStudios/data-quality-gate-examples --skill quality-preflight
```

For Claude Code, add the Sameagol Studios marketplace and install this product:

```sh
claude plugin marketplace add SameagolStudios/supplier-feed-examples
claude plugin install contentsweep-quality@contentsweep
```

The marketplace contains Supplier Feeds, Data Quality Gate, Inspector, Schema Mapper, DAG Doctor and Deployment Fixer. Each plugin loads its existing product skill and companion references. Installation grants no upload, spending, business-rule approval or destination-write permission. MCP connections and runtime dependencies are configured separately using the bundled [agent setup](skills/contentsweep-quality/AGENT_SETUP.md). Review the supported scope, privacy, free/local options and current hosted pricing before use.
<!-- contentsweep-skill-distribution:end -->

<!-- contentsweep-client-distribution:begin -->
## Gemini, Kilo, Cline and Cursor

Proven whole-file preflight for CRM imports, with continue, block and warning decisions. Repeatable demo catches a duplicate at row 12,002.

Follow [client installation and recovery](CLIENTS.md). Native configuration examples, required settings, the existing skill and supported scope are included. Catalog submission and acceptance are recorded separately.
<!-- contentsweep-client-distribution:end -->

<!-- contentsweep-product-demo:begin -->
## Reproduce the product demo

Catch a duplicate at row 12,002 before a CRM write.

[Sample walkthrough](https://sameagolstudios.com/quality/demo) · [Runnable package](demo/README.md) · [Native agent evidence](demo/agent-evidence.json)

Owned synthetic input, actual recorded output, expected stop cases, checksums, installation and pricing. The page reports native agent verification separately from deterministic MCP checks. Live hosted execution uses your own private credentials and explicit evaluation allowance.
<!-- contentsweep-product-demo:end -->

## Why is a missing email different from a space in a CSV?

A blank cell and a cell containing one space can look alike in a spreadsheet. The [synthetic CRM contract](https://sameagolstudios.com/quality/demo) treats the empty string as null but leaves whitespace-only strings as text. The required-email rule checks nulls. That difference matters if the destination cannot use whitespace as an email.

Keep the original export intact. Run this in the extracted demo to create two alternatives in memory and inspect the policy switches.

```python
import csv
import io
import json
from pathlib import Path

folder = Path("fixtures")
policy = json.loads((folder / "contract.json").read_text())
row = next(csv.DictReader(io.StringIO((folder / "continue.csv").read_text())))
for value in ("", " "):
    changed = dict(row, email=value)
    is_null = (
        (not value and policy["nulls"]["empty_string"])
        or (bool(value) and not value.strip() and policy["nulls"]["whitespace_string"])
    )
    print(changed["lead_id"], repr(changed["email"]), is_null)
```

Expect `001 '' True` and `001 ' ' False`. In the actual evaluator the empty value blocks on `required-email`; one space passes that fixture. Set `whitespace_string` to `true` in a reviewed copy of the contract if blanks must include whitespace, then retest both inputs. That still leaves email syntax or deliverability as a separate requirement. Keep the CRM write behind the approved decision.

[Try the contract and the clean control](https://sameagolstudios.com/quality/demo).

## Should a header-only CSV count as a successful daily CRM export?

A file can have the right columns and still supply zero records. If a daily export normally has entries, an empty delivery deserves a different decision from a clean import. The [synthetic CRM preflight contract](https://sameagolstudios.com/quality/demo) has a minimum of one data record.

From the extracted sample, compare the saved clean CSV and a header-only copy in memory.

```python
import csv
import io
import json
from pathlib import Path

folder = Path("fixtures")
contract = json.loads((folder / "contract.json").read_text())
rule = next(rule for rule in contract["rules"] if rule["id"] == "nonempty-file")
original = (folder / "continue.csv").read_text()
header_only = original.splitlines()[0] + "\n"
for name, text in (("clean", original), ("header-only", header_only)):
    count = sum(1 for row in csv.DictReader(io.StringIO(text)))
    print(name, count, rule["min"], count >= rule["min"])
```

Expect `clean 2 1 True` and `header-only 0 1 False`. The actual contract passes the clean control and blocks the header-only copy. Ask the export owner whether an empty day is valid. If it is, record the no-op separately from a missing or failed export; a reviewed contract should express the difference. Keep any CRM write behind the final decision.

[Try the sample CSV and contract](https://sameagolstudios.com/quality/demo).

## How do you find the duplicate identified as record 12,002?

A validation report points to a data record in the CSV that was checked. Sorting the file before inspecting the finding can change what is at that position. Use the original bytes and retain the lead ID when asking the source owner to review the duplicate.

From the extracted [CRM preflight sample](https://sameagolstudios.com/quality/demo), run this Python 3 check on the original synthetic file.

```python
import csv
from pathlib import Path

with Path("fixtures", "block.csv").open(newline="") as data:
    for position, row in enumerate(csv.DictReader(data), start=1):
        if position in (1, 12002):
            print(position, row["lead_id"])
```

Expect `1 0` and `12002 0`. The sample contract reports the later record under `unique-id` and blocks the import. The numbering excludes the header. Use a CSV reader for the lookup so a line break inside a quoted field stays in the same record. Have the source owner decide which row should survive or whether the export has the wrong identifier. Recheck the exact revised file before a CRM write.

[Download the duplicate example and contract](https://sameagolstudios.com/quality/demo).
