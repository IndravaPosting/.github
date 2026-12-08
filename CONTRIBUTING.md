# Contributing to Indrava repositories

Thanks for helping. This file is the default for every repository in the organization; a
repository's own CONTRIBUTING.md or README takes precedence for its build and test commands.

1. Open an issue first for anything larger than a small fix, so we can agree on the shape.
2. Fork, branch from `main`, keep the change focused, and add or update tests.
3. Tests never call the real API: mock HTTP.
4. SDKs, the CLI and the Postman collection are generated from
   [indrava-openapi](https://github.com/IndravaPosting/indrava-openapi). Fix the spec or the
   generator, not the generated output.
5. Open a pull request using the template. Follow the [code of conduct](CODE_OF_CONDUCT.md).

By contributing you agree your work is released under the MIT license of the repository.
