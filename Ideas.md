things we might consider addressing in the future


### rename `gabbi-run` script to `gabbi`

@FND argues that to users of `gabbi-run` (who don't necessarily know/care about
the underlying Python implementation details), that command _is_ gabbi - so
there's no reason to introduce an artificial distinction (which feels a little
like CLI invocations are second-class citizens)

@cdent is afraid such overloading (Python package vs. CLI command) will create
ambiguity

note that such a change would not be backwards-compatible unless we keep a
`gabbi-run` alias (with deprecation warning)


### provide user-friendly output

currently `gabbi-run` uses `unittest.TextTestRunner`, which is potentially
confusing to non-Pythonistas - it would be useful to have a more generic,
non-Python-specific reporter:

    ✓ retrieve items
    ✓ retrieve an individual item
    ✗ create a new item
    ✓ delete an item
