# peachq-starter

Run your q project's tests in GitHub Actions on [peachq](https://github.com/peachq-org/peachq), a q that any runner
may download and use for CI (see [peachq's license](#peachqs-license)). Click **Use this template**, or copy the workflow below.

```yaml
# .github/workflows/peachq.yml
steps:
  - uses: actions/checkout@<sha>
    with: {persist-credentials: false}
  - uses: peachq-org/setup-peachq@v1.1.0
    with:
      version: 0.94.20261210
  - run: $QCMD tests/run.q -classic
  - if: always()
    uses: actions/upload-artifact@<sha>
    with: {name: peachq-junit, path: junit.xml}
```

This repo is that workflow plus one small project:

- `src/math.q` holds the code.
- `tests/mathTest.q` holds the [qunit](tests/qunit.q) tests.
- `tests/run.q` runs them, writes `junit.xml`, and exits 1 if any test fails.

`-classic` gives kdb+'s display and error text, so tests written against kdb+ output compare like for like. It is
peachq's default from 0.94; passing it keeps the same behaviour on older pins. Each
engine's arguments go after the script: `q [file] [-options]`. The workflow runs on Linux; add `macos-latest` or
`windows-latest` if you ship there. Its steps run in bash on every runner (`defaults: run: shell: bash`), so on Windows
`$QCMD` still works instead of being an empty PowerShell variable. To install peachq without a third-party action, see
[setup-peachq](https://github.com/peachq-org/setup-peachq#without-the-action-download-from-peachqorg).

## Just check it loads

Have no tests yet? Put this in `tests/load.q`, and run `$QCMD tests/load.q -classic`:

```q
@[system; "l src/math.q"; {-2 "load failed: ",x; exit 1}];
-1 "loaded";
exit 0;
```

## Use your own test runner

Replace the `run:` line with your runner's command, for example `$QCMD tests/all.q -classic`. Its exit code is the
verdict. Upload whatever JUnit XML it writes as `peachq-junit`.

## Failures on peachq

If some tests are known to fail on peachq, list them however your runner allows. Think a failure is a peachq bug? Raise an issue: https://github.com/peachq-org/peachq/issues/new?template=compat.yml

## License

This template is MIT, see [LICENSE](LICENSE). `tests/qunit.q` is © TimeStored, MIT (SPDX header in the file).

### peachq's license

From 0.94, peachq itself is licensed under the Business Source License 1.1 (Licensor TimeStored Ltd). Anyone may use
it for anything other than production: development, testing, CI and evaluation are non-production, so running your
tests with this workflow is free. Individuals may also use it in production for their own personal purposes;
production use by a company needs a commercial license. Each version becomes MIT two years after it is published, and
versions before 0.94 are MIT. Terms: [peachq.org/license](https://peachq.org/license).
