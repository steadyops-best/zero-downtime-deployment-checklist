# When can you turn off blue after a traffic switch?

Green now serves all new checkout requests. A payment provider will retry a callback in ten minutes. The callback was created by blue. Which version will finish the order?

Use this tabletop exercise to decide when to release the old capacity. It assumes a shared order store, separate workers and a stable public callback address. All times and IDs are fictional.

## Follow one order across the switch

| UTC | Observation | Can blue retire? |
|---|---|---|
| 14:00 | Blue accepts order B17 and records a pending payment. | No. Record the order and the handler that owns its completion. |
| 14:01 | Green receives all new HTTP requests. Blue still has one open stream. | No. Check active connections and outstanding jobs separately. |
| 14:03 | The stream closes. A callback for B17 reaches green and fails because it lacks a field added in the new schema. | No. Hold retirement and protect the pending order. |
| 14:13 | In an isolated replay, a compatible handler accepts the old payload twice and records only one payment and one fulfillment event. | Still pending. A fixture cannot resolve the real outstanding callback. |
| 14:16 | The authorized operator confirms B17 completed once, no old jobs remain and the designated reversal window has closed. | Eligible for review if future retries have a compatible owner and rollback capacity is covered. |

A connection drain only covers a portion of the timeline. For example, [AWS target deregistration](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#deregistration-delay) addresses requests in flight. A later webhook starts a separate request.

## Rehearse the failure before the next release

In a sandbox with delivery to external systems disabled, send the old callback fixture twice through the same handler green will use. Keep the provider event ID fixed. Then send a second valid payment for a different order with a new ID.

| Test input | Expected cumulative paid orders | Expected cumulative fulfillment events |
|---|---:|---:|
| Event E17 for B17 | 1 | 1 |
| Retry E17 for B17 | 1 | 1 |
| Event E18 for B18 | 2 | 2 |

The final row catches a handler that suppresses legitimate payments along with duplicates. Inspect the order IDs, amounts and event identities behind the totals. A successful HTTP response alone leaves that work unverified.

## Record a blocked decision in CI

From the repository root, use Python 3 in a POSIX shell to model the failed callback. The example changes only a temporary copy.

```sh
work=$(mktemp -d)
python3 - "$work/pending.json" <<'PY'
import json
import sys
from pathlib import Path

data = json.loads(Path("examples/release.json").read_text())
data["controls"]["business_transaction_passed"] = False
Path(sys.argv[1]).write_text(json.dumps(data))
PY
python3 tools/release_gate.py "$work/pending.json" --output "$work/report.md"
```

Expect exit **1**, **BLOCK**, **9 / 10** and the missing control `business_transaction_passed`. The [gate](../USAGE.md) reads your answers. It cannot observe callbacks or decide when to release capacity.

Keep the old handler available under a single designated processing owner while the discrepancy is open. Avoid running two independent consumers against the same payment. Record outstanding IDs privately, the next retry time, remaining sessions, queue ownership and the reversal deadline in the [release record](../release-evidence-template.md).

For an earlier decision, see [when to stop increasing traffic](blue-green-traffic-switch-decision.md). The [SteadyOps Blue/Green guide](https://steadyops.best/articles/zero-downtime-bluegreen-deployments/) covers application and schema compatibility during the switch.
