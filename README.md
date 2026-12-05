# .github

Organization defaults and the shared AI workflows.

## Reusable workflows

- `scope-classify.yml`: classifies a pull request's CI scope from its diff
  and metadata, and falls back to full CI.

Call it from a job:

```yaml
uses: JacobPEvans-ai/.github/.github/workflows/scope-classify.yml@v1
```
