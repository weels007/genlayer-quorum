# What changed

`contracts/Quorum.py`: `MAX_STALL_SECONDS` (2 days), `Grant.stall_deadline`, and
`refund_stalled(grant_id)` — OPEN only, past the stall, returning the donor's
deposit and the refuter's stake to their own parties without another successful
reading. Proven by
`tests/direct/test_readings.py::test_a_disputed_grant_is_refunded_when_no_reading_completes`,
`::test_a_grant_with_one_undecided_reading_is_refunded_after_the_stall`, and new
`::test_every_reading_failing_still_refunds_a_disputed_grant` and
`::test_every_later_reading_failing_still_refunds_the_grant`. Money paths are
green: `withdraw_credit` pays the whole credit including leftovers, the ledger
moves by all of it, an undecided receipt is re-sent. Studio timeout 60→90 min
after 503s cancelled a run. The stall is chain time, so failing every reading is
shown in-memory. Address 0xC5C5…dc28, revision f20bea268fad.
