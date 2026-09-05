Every test here corresponds to a defect that produced **plausible but wrong**
numbers during development — the dangerous kind, since nothing raises and the
panel still renders. See [Traps](Traps) for the catalogue of what they guard.


```bash
uv run pytest tests/ -q
uv run ruff check .
```

<!--stats:tests-->410<!--/stats--> tests across both builds. Every one corresponds to a defect that produced
plausible but wrong numbers during development — the dangerous kind, since
nothing raises and the panel still renders. `tests/test_callrpt.py` and
`tests/test_lineage.py` cover the FFIEC path and need no cached data for all
but their integration cases.

## The FFIEC suite


```bash
uv run pytest tests/test_callrpt.py tests/test_lineage.py -q
```

82 tests. The unit tests build a bulk file in memory with the real row shape,
and a small NIC by monkeypatching the structure loaders, so they run without
`data/raw`; the integration tests are skipped when no quarter or no NIC file is
cached. The strongest are `test_partition_ties_for_a_real_quarter` (and its
2001 twin), which assert across every filer in a quarter that the loan
categories never sum to *more* than RC-C's own total, and
`test_rcn_categories_reproduce_the_forms_total`, which holds the pre-2017
RC-N total construction to the form's own total where both exist.
`test_lineage.py` pins lineage completeness over the universe, that a
predecessor and its successor are never both summed in a quarter, and that
Colonial, Washington Mutual, First Republic and Park National are flagged as
FDIC-assisted.

