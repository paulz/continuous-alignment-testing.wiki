See example workflow: https://github.com/thisisartium/continuous-alignment-testing/actions/workflows/cat-test-examples.yml

Goal is to setup reproducible environment for observing N runs.
- takes time
- need to save artifacts
- need to minimize noise

## Example

Create secrets: [link][new-secret]
- `OPENAI_API_KEY`
- `GOOGLE_CREDENTIALS` contents of credentials.json

### Setup

[new-secret]: https://github.com/paulz/continuous-alignment-testing/settings/secrets/actions/new