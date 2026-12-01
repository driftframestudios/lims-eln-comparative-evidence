# Pages and comparison reports

## Build the Pages candidate

The repository's Pages builder turns both synthetic comparison routes into a small
inspection site. The Golden Specimen result is the primary reading path, and the
contract-shape reference remains available beside it. Each readable report and JSON
file preserves the exact bytes produced by the comparator. The surrounding index
explains what each report establishes, links every material source file at one full
Git revision, and records each projected file's byte count and SHA-256 identity.

Run the builder from a clean checkout at the exact revision being inspected:

```bash
python3 -I -S -B tools/build_pages.py \
  --source-revision <40-character-source-revision> \
  --output ../lims-eln-comparative-pages
```

The default canonical location is the repository's GitHub Pages project path. A
receiver can supply a verified HTTPS origin and matching CNAME explicitly when the
publication route is selected. The fresh output directory lives outside the source
worktree, keeps retained files visible, and gives each build one complete inventory.

The isolated Python invocation keeps caller package paths, site customization, and
cached project bytecode outside the publication runtime. The builder clears
caller-supplied Git redirection and configuration variables, then
confirms the repository root, origin, private Git directory, exact `HEAD`, index, and
worktree. Every tracked path must resolve to a regular `HEAD` blob with the same bytes
and executable bit in the index and worktree. Report inputs and contract resources are
materialized from those blobs into a temporary source tree outside the checkout. A
fresh isolated worker loads the committed Python source from that tree. The same source
identity is rechecked immediately before the complete candidate is moved into its
destination.

### Candidate contents

The candidate contains:

- an accessible, responsive report index;
- the byte-identical Golden Specimen `comparison.json` and `comparison.html` runtime
  outputs as the primary inspection route;
- the byte-identical contract-shape reference report as a separate comparison
  exercise;
- a short data-use and crawler-intent note;
- the approved MAPS Evaluations then BIG-bench marker stack on every HTML page;
- `.nojekyll`; and
- `projection-manifest.json`, which binds every other projected file to its byte
  count, SHA-256 identity, and source revision. The receiving publication check
  records the manifest's own digest.

### Verify the candidate and accepted release

`python3 tools/validate_repository.py` builds two isolated candidates and compares
the complete inventories byte for byte.
The accepted 0.3.2 comparison is content-addressed by its constellation lock,
both report digests, and source-constellation digest. Signed tag
`comparison-v0.3.2` identifies accepted commit
`0289ff835c790693a769347e69da0abdcfaa47de`; the comparison and release share Git
tree `60c85e4206e2d487dac83d521401816dec0f34ae`. The additive promotion
observation binds those objects, the reproducible release archive, and the
successful hosted check.

The accepted 0.3.2 observation carrier is
`2cca88982444ebc8280f9eb2891d97bf25dbeb95`: it contains the exact
promotion-observation blob, descends from that signed release, and supplies the
Pages `sourceRevision`. Docs revision
`6ccc087875b439eb70304771f534434acae3f01c` publishes the complete projection at
`https://cometspectrum.io/`. Its manifest has SHA-256
`38d01a78be6804d04bc4f24c412777b8cb08fe2c65372e278480c106b4bcbeea`.
Pages run `33839764767` completed successfully; every hosted file matched the
generated projection byte for byte. Desktop and narrow-viewport browser review
also confirmed a page-contained, keyboard-focusable table scroller and readable
Classification values.

The historical promotion receipt records the signed `comparison-v0.3.1` release:
its tag object, accepted commit and tree, reproducible archive, and successful
hosted checks. Its later observation carrier
`fadbb1aba21a828eb56ee35c0abb4bb32b7f498c` and docs revision
`ff9a82f78b15b07ab90774032d2ec7a7bfd2bcd1` preserve the prior public projection.
The living release role retains that complete publication record alongside the
current 0.3.2 coordinates. Both releases keep the comparison's simulated authority,
separate environment-observed path, and zero production-authorization effect.

The Golden report identity includes the accepted Program, Governance, Enterprise,
and Simulation source coordinates. Each Comparator release retains its own
immutable record. A later accepted main commit containing the release observation
supplies the Pages `sourceRevision`. The 0.3.2 relationship preserves reviewed
Golden report digest
`sha256:a2f92ae4acb9fb7d835d0a9b126bb1932ae69b06b094303180dd9fea7217b77c`.

## Verify comparison reports

The aggregate repository check creates the JSON and HTML reports twice in isolated
directories and compares their exact bytes. The report binds each input's source and
provenance by digest while governed locators and non-reportable values remain outside
both outputs. Comparison-profile paths use one canonical object-and-array format,
so a malformed or ambiguous path returns to profile correction before it can be
treated as missing evidence.

Report artifact verification requires an operating system with `O_NOFOLLOW` support
and opens each leaf through that descriptor boundary. The report root and its parent
directory remain deployment-owned coordinates; a deployment that permits concurrent
directory replacement supplies an additional directory-descriptor or isolation
boundary before verification begins.

[`docs/migration-mechanism-comparison.md`](docs/migration-mechanism-comparison.md)
defines this comparison boundary and its residual architecture decision.

[Return to the comparison README](README.md).
