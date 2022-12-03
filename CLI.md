# CLI Usage

Mihama comes with the CLI to manage OSV data.

**get**

```bash
$ python -m mihama.cli get --help
Usage: python -m mihama.cli get [OPTIONS] ID

  Get OSV vulnerability by ID

Arguments:
  ID  [required]

Options:
  --help  Show this message and exit.
```

**delete**

```bash
$ python -m mihama.cli delete --help
Usage: python -m mihama.cli delete [OPTIONS] ID

  Delete OSV vulnerability by ID

Arguments:
  ID  [required]

Options:
  --force-delete / --no-force-delete
                                  Whether to delete vulnerability without
                                  confirmation  [default: no-force-delete]
  --help                          Show this message and exit.
```

**update**

```bash
$ python -m mihama.cli update --help
Usage: python -m mihama.cli update [OPTIONS]

  Update OSV vulnerabilities

Options:
  --ecosystems TEXT             [default: npm, Maven, Go, NuGet, PyPI,
                                RubyGems, crates.io, Packagist, Linux, OSS-
                                Fuzz]
  --overwrite / --no-overwrite  Whether to overwrite vulnerability data of the
                                same ID  [default: overwrite]
  --help                        Show this message and exit.
```

**cleanup**

```bash
$ python -m mihama.cli cleanup --help
Usage: python -m mihama.cli cleanup [OPTIONS]

  Remove all OSV vulnerabilities

Options:
  --force-delete / --no-force-delete
                                  Whether to delete vulnerabilities without
                                  confirmation  [default: no-force-delete]
  --help                          Show this message and exit.
```

