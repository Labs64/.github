# Contributing

Thanks for helping improve the Labs64 NetLicensing clients.

## Before you start

- Bugs and feature requests: open an issue in the affected client repository using the templates.
- Security problems: do not open an issue; follow [SECURITY.md](SECURITY.md).
- Questions about the API: see the [NetLicensing REST API documentation](https://netlicensing.io/wiki/restful-api).

## Workflow

1. Fork the repository and create a branch from `master`.
2. Make the change, keeping the style and structure of the surrounding code.
3. Update the README and doc comments when behaviour changes.
4. Run the checks the repository's CI runs. The workflow under `.github/workflows/` is the source of
   truth; for most clients that means formatting, linting, the test suite and a build.
5. Open a pull request that describes the change and links the issue.

Keep pull requests focused: one fix or feature per pull request. Add a test for new behaviour. Do not
put secrets, API keys or customer data in code, tests or logs.

## License

By contributing you agree that your contribution is licensed under the Apache License 2.0, like the
rest of the project.
