# atlas-ui

A browser-based visual explorer for [atlas](https://github.com/semantic-namespace/atlas)
registries: the entities, their aspects and how they depend on each other,
served from the REPL that holds the registry.

> **Proof of concept.** Three client generations live here: v1 (graph),
> v2 (aspect and entity maps) and v3 (an SSE browser that follows the
> editor). Interfaces may change.

## Use

```clojure
;; deps.edn
{:deps {io.github.semantic-namespace/atlas-ui
        {:git/url "https://github.com/semantic-namespace/atlas-ui"
         :git/sha "<sha>"}}}
```

```clojure
(require '[atlas.atlas-ui.server :as ui])
(ui/start!)                       ; http://localhost:8082, the live registry
(ui/start! {:ui-version :v2})
(ui/stop! 8082)
```

A git dependency serves the compiled clients only once they're built (see
Develop): the compiled JavaScript isn't committed. The Clojars jar includes
them.

- [docs/visual-explorer.md](docs/visual-explorer.md): v1 and v2
- [docs/ui-v3.md](docs/ui-v3.md): v3

## Develop

```sh
npm install
npx shadow-cljs release atlas-ui atlas-ui-v2 atlas-ui-v3   # compile the clients
npx shadow-cljs watch atlas-ui-v3                          # or watch one
clojure -M:repl                                            # REPL with the server
clojure -M:repl:local                                      # atlas core from ../atlas/core
./build-and-deploy.sh --install                            # jar into ~/.m2
```

shadow-cljs reads its sources and dependencies from `deps.edn` (the
`:cljs` alias). atlas core is pinned there by sha.

The UI lived in atlas's `ui/` until atlas 25d0d2c; this repo keeps its history.
