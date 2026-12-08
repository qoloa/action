# Qoloa copy check

Flags vague, inflated or AI-sounding product copy in your repo and marks the exact lines in your pull requests. It reads your Markdown, HTML, JSX/TSX, string files and locale JSON, and checks them against your `LANGUAGE.md` if you have one.

It runs on the GitHub runner. Nothing is sent to Qoloa, and it needs no account or key.

## Use it

Add `.github/workflows/qoloa.yml` to your repo:

```yaml
on: pull_request
jobs:
  copy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: qoloa/action@v1
```

Each problem shows up as an annotation on the changed line, with what's wrong and how to fix it, and the job summary lists them all.

## Options

| Input | Default | What it does |
| --- | --- | --- |
| `path` | `.` | File or folder to check |
| `strict` | `false` | Fail the job when Qoloa finds a problem |

## Same checks on your machine

```sh
npx -y @qoloa/cli scan .
```

Qoloa Pro adds rewrites in 10 languages and pull-request checks that suggest the fixed line. See [qoloa.ai/pricing](https://qoloa.ai/pricing).

## License

MIT
