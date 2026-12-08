# Pipeline configs

Copies of the Epicenter pipeline configs for this project. The live copies are
`config/pipeline/<name>.cfg1` on the Epicenter project and are **not** part of the
git checkout, so re-upload from here after a reset:

```bash
cd interface
npm run pipeline -- upload build        # uploads pipeline/build.cfg1
npm run pipeline -- run build           # runs it and tails the log
npm run pipeline -- list build          # audit history
```

| Config          | Branch    | Use                                             |
| --------------- | --------- | ----------------------------------------------- |
| `build.cfg1`    | `main`    | Production build; run after merging to `main`.  |
| `build-dev.cfg1`| `develop` | Builds the development branch.                  |
| `sync.cfg1`     | `main`    | Git sync only (no build); used in the QA walkthrough to show `src/` filling up. |

To recreate either build in the Dashboard, add these operations in order.

| Operation | Settings |
| --- | --- |
| Git Synchronize | Branch `main` for `build`, or `develop` for `build-dev` |
| NPM | Interface, Node 24, `npm ci` |
| NPM | Interface, Node 24, `npm run build` |
| Clean | Empty target after the build succeeds |
| Copy | Interface from `dist` to the root, plus Model from root to root. Leave root path fields blank. |

The served entry point is `target/interface/index.html`. Its assets sit alongside
it in `assets/`, and the workbook and context belong in `target/model/`.
The `sync` pipeline ends after Git Synchronize and leaves target untouched.
