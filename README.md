# scafctl-plugin-sleep

Sleep/delay provider plugin for scafctl. Pauses workflow execution for a
configurable duration. Useful for rate limiting, waiting for external systems,
or pacing workflow execution.

## Installation

~~~bash
# Build from source using scafctl actions.yaml
scafctl run action build

# Or download from releases
gh release download --repo github.com/oakwood-commons/scafctl-plugin-sleep
~~~

## Usage

Declare the `sleep` plugin in `bundle.plugins` and reference the **sleep**
provider in resolvers or workflow actions (see [examples/solution.yaml](examples/solution.yaml)
for a complete runnable example):

~~~yaml
bundle:
  plugins:
    - name: sleep
      kind: provider
      version: ">=0.1.0"

spec:
  resolvers:
    waitForDeploy:
      resolve:
        with:
          - provider: sleep
            inputs:
              duration: "5s"
~~~

Validate and run the bundled example solution:

~~~bash
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
# Run tests
scafctl run action test

# Run tests with coverage
scafctl run action test-cover

# Check formatting (gofmt -s)
scafctl run action format-check

# Run linter
scafctl run action lint

# Build plugin binary
scafctl run action build

# Full local CI pipeline
scafctl run action ci
~~~

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
