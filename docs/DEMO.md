# Demo

```bash
node bin/github-profile-readme-doctor.js examples/good.md --profile strict
```

Expected result: grade A.

```bash
node bin/github-profile-readme-doctor.js examples/bad.md --format markdown
```

Expected result: missing projects, placeholder wording, localhost link, contact/tech/usage gaps.
