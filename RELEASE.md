# Releasing Payload Analyzer

Every file ships from the repository root on `main`. A release is a commit on `main` plus a GitHub release with
the tag `vX.Y.Z`.

## Steps

1. Raise `ANALYZER_VERSION` in `payload_analyzer.py` (and the rule catalogue version when rules changed), and
   describe the new behaviour in `PAYLOAD_ANALYZER.md`.
2. Run `python -I -m unittest discover -s tests` with Node.js on `PATH`, so the report script checks run too.
3. Check `report_builder.py` for new caps: search for `slice(0,`, `[:N]`, "more" and truncation. Only chart
   pictures may aggregate; dates, hash prefixes and labels with a full-text title are fine.
4. Scan the difference for anything taken from a real incident (host names, addresses, paths, accounts) and for
   signature strings in plain text. Fixtures use invented values only.
5. Commit with a no-reply address, push `main`, then
   `gh release create vX.Y.Z -R Darkaxt/payload-analyzer --title "Payload Analyzer X.Y.Z"` with short notes.

A change to the documentation alone needs no version and no release.

## Rules a change must keep

**Classification**
- Purpose priority: `rce` > `file_access` > `sqli` > `xss` > `ssrf`. Template injection counts as `rce`.
- Classify by intent, from the payload alone. Whether it worked is not part of the answer.
- SQL phases: *probing* is syntax, boolean and existence checks; *enumeration* is structure, environment, counts
  and sizes; *extraction* is stored values, through any channel, blind inference included.
- Anything returned through an error call is extraction, except a pure count or size (enumeration). Calls with
  only constant arguments are probing.
- Static parts of a payload are resolved while decoding. Delay arguments, data references and intentional errors
  stay verbatim.

**Report**
- No caps: no "N more", no first-N rows, no clipped values and no top-N lists.
- Series are an internal way to find related payloads, so they get no section of their own.
- Traffic that is not an attack appears only as an aggregate count or as benign periods.
- Each distinct error call is its own labelled injected section.
- The report's data is encoded, so the browser's text search cannot find it: offer in-report tools such as the
  focus filter, or `report_builder.py --find`.

**Files**
- Standard library only. Detection tables stay encoded and signature strings split, so that endpoint antivirus
  does not flag the sources.

## Testing notes

Review inputs must include SQL-like values inside JSON fields: a crash once appeared only there.
