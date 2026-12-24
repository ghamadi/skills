# branch-review

Reviews the checked-out branch against a base ref before merge and reports only the issues the branch introduces. It
never edits the code under review.

## Usage

Run it from inside the repository, with the branch to review checked out. It runs only when you invoke it.

```
/branch-review --base <ref> [context]
```

`--base` is used exactly as it exists locally, so fetch first if you want to review against the latest remote:

```
git fetch origin
```

Basic review:

```
/branch-review --base origin/main
```

With context, which is free text and overrides anything the review would infer:

```
/branch-review --base origin/main Adds partial refunds. Bypassing the repository layer in refund.ts is intentional.
The flaky test in invoice.test.ts already fails on main. Treat src/api/generated/* as generated.
```

Useful context includes the change's intent, intentional divergence from existing patterns, known issues on the base,
and generated paths to exclude.

## What it does

1. Lists everything that changed since the merge-base, including uncommitted and untracked files, and any merge
   conflicts with the base.
2. Runs the project's own type-check, lint, and test commands, and separates introduced failures from pre-existing ones.
3. Reviews every changed unit and the consumers of each changed contract, then verifies each candidate finding against
   the code.

## Output

A report with a summary, the check results, and findings ordered by severity (high, medium, low). An example finding:

```markdown
### 1. Refund can exceed the captured amount · high

**Where:** src/billing/refund.ts:42 **Issue:** `refundOrder()` does not subtract earlier partial refunds from the
refundable amount. **Impact:** Customers can be refunded more than they paid. **Action:** Check the amount against the
captured total minus existing refunds, and reject anything above it.
```

A finding that could not be confirmed is marked `unverified` and states the assumption it rests on.
