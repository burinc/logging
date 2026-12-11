# clojure.tools.logging for jolt

A port of [org.clojure/tools.logging](https://github.com/clojure/tools.logging)
to jolt (Clojure on Chez Scheme). Same API — `info`/`warn`/`error`/`debug`,
`logf`/`logp`, `enabled?`, `spy`/`spyf`, `with-logs`, `log-capture!` — over a
default stderr backend that logs `:info` and above.

```clojure
(require '[clojure.tools.logging :as log])
(log/info "starting" {:port 3000})
(log/debug "suppressed by default")
```

Pull it from git in a `deps.edn`:

```clojure
{:deps {org.clojure/tools.logging
        {:git/url "https://github.com/jolt-lang/logging" :git/sha "..."}}}
```

## Test

```bash
jolt -M:test      # needs jolt (jolt-lang/jolt) on PATH
```

## Releasing

`CHANGELOG.md` lists changes under `## [Unreleased]` as they merge. To cut a
release:

1. In a PR, move those entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading,
   leave `## [Unreleased]` empty above it, and merge.
2. Tag the merge commit on main and push the tag:
   `git tag -a vX.Y.Z -m vX.Y.Z <sha> && git push origin vX.Y.Z`.

The tag runs `.github/workflows/release.yml`: the checks run against the
tagged commit, the tag is checked to be on main, and a GitHub release is
published with that version's changelog section as its notes. The
[cascade](https://github.com/jolt-lang/ci-builds) also tags this repo when it
moves a jolt-lang pin; a tag with no changelog section gets GitHub's generated
notes instead. A tag that fails makes no release. Fix forward and tag the next
version.
