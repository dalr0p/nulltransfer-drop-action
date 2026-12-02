# NullTransfer drop (GitHub Action)

Seal build files inside the runner and leave them as an expiring drop. Nothing readable leaves the runner: files are encrypted there, and the key travels only in the pickup link.

```yaml
- uses: dalr0p/nulltransfer-drop-action@v1
  id: drop
  with:
    path: dist/app.zip
    key: ${{ secrets.NULLTRANSFER_KEY }}
    burn: 3d
    pickups: 2

- name: Hand over the link
  run: echo "Pick it up at the link in the next step's private output"
  # steps.drop.outputs.link is masked in logs; send it somewhere private, not to a public log.
```

Inputs: `path` (files, globs work), `key` (a Dead drop or API key, from a secret), `burn` (30m, 12h, 7d), `pickups` (default 1), `code` (`true` to also require a 6-digit access code).

Outputs: `link`, and `code` when asked for. Both are masked in the run log.
