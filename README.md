# font-converter-to-pfb

## How a change reaches main

Push the font under `src/` on a branch of your own: a workflow generates its glyphs and
commits `dist/` there. Then open the pull request to `develop`. `main` moves only by a promotion
the owner orders ([kodflow/post-commit](https://github.com/kodflow/post-commit/blob/main/flow/README.md)).
