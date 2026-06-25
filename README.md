# Gravitee.io CLI — klinux fork

![pythonversion](https://img.shields.io/badge/python-3-brightgreen.svg?logo=Python&style=for-the-badge)

> **Maintained fork of [graviteeio-cli](https://github.com/gravitee-io/graviteeio-cli)**
> (Apache-2.0). Carries a few fixes on top of upstream `0.4`:
> - accept a Resource `configuration` object in the `gio_apim` definition
>   schema (upstream required a string);
> - a pathlib resolution fix;
> - an option to skip TLS verification against the Management API.
>
> Consumed by the [gocdnext](https://github.com/klinux/gocdnext) gravitee
> plugin. See `LICENSE.txt` and `NOTICE` for attribution.

A command line client for [Gravitee.io](https://gravitee.io/) API Platform.

``graviteeio-cli`` is a CLI (Command Line Interface) which helps you to manage Gravitee.io eco-system.
It allows to automate actions for all modules of the platform.

## Gravitee CLI Documentation

The Gravitee CLI documentation is available [here](/docs) has been deprecated on https://docs.gravitee.io.

## Requirements

* Python 3.5 or more

## Setup


Install cli using `pip`.

Use pip to install the latest stable version:

```console
$ pip install graviteeio-cli
```

## Usage

```console
$ gio <module> <command>
```

| Platform module                              | Module           |
| -------------------------------------------- |:----------------:|
| [API Management](https://docs.gravitee.io/cli/reference/am/cli_am_overview.html)      | `apim`           |
| [Access Management](https://docs.gravitee.io/cli/reference/apim/cli_apim_overview.html)     | `am`             |

