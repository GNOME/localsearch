# LocalSearch HACKING guide

This file contains information useful for developers who want to improve
LocalSearch.

## Automated testing

You can run the LocalSearch testsuite from a build directory using the `meson
test` command.

LocalSearch main GitLab repository runs the tests automatically in CI. The
`.gitlab-ci.yml` file controls this. Here are the latest tests that were run:

 * https://gitlab.gnome.org/GNOME/localsearch/pipelines

Most distros also run the test suite as part of their building process.

## Manual testing

LocalSearch is a set of services that run as part of the user session for
logged-in users, plus a commandline interface. Running a local build of
LocalSearch requires some setup steps, described here.

### Installation

You must install the local build to run it. The simplest option is to create a
`_install` directory in the source tree and configure Meson to use that:

    meson configure --prefix=<path to build tree>/_install

You can then install your local build using `ninja install`.

### Environment

As a user service, the LocalSearch indexer expects to be managed by the user
session bus, to read configuration from the user's DConf database, and store
read and write data within the user's home directory.

When testing a local build, you should isolate it from the user session, user
settings and user data. Each of these things is controlled by environment
variables:

 * `DBUS_SESSION_BUS_ADDRESS` sets the address of the session bus. Use a
   tool like `dbus-run-session` to start a clean, empty bus. Note that D-Bus
   can autostart services and the default config will start the ones in /usr.
 * `DCONF_PROFILE` sets an alternative DConf database to read and write
   configuration.
 * `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, and `XDG_DATA_HOME` set the
   user config, cache and data directories respectively.

Managing these variables is a chore, so we have a tool to help:
`localsearch test-sandbox`. This tool sets up an appropriate message bus,
DConf profile and temporary data directories, then sets up appropriate
environment variables and runs a child process. By default the child
process is a shell, but you can run other commands.

Here's a simple example that will show the status of the indexer. The
`localsearch status` command will start the indexer daemon via D-Bus
auto-activation, and it will run from your local install prefix.
Try it!

    ./_install/bin/localsearch test-sandbox -- localsearch status

You can start the indexer manually, which is helpful for enabling detailed
logging and attaching debugging tools. To do this, run it as a regular
program in the sandbox. The binary is `libexec/localsearch-3`.

On startup, `test-sandbox` tool prints out all environment variables that it
sets on startup. You can use this to run multiple commands in parallel in
the same sandbox -- for example, open a second shell, `export` each of the
environment variables, and run the `localsearch` CLI tool against an
indexer process you manually started.

## Logging

The following environment variables control logging from LocalSearch daemons:

  * `G_MESSAGES_DEBUG`: controls log output from all GLib-based libraries
    in the current process. Use `G_MESSAGES_DEBUG=all` to see every logging
    message.
  * `LOCALSEARCH_DEBUG`: takes a comma-separated list of keywords to enable
    extra debugging output. Use the keyword 'help' for a list of keywords.

    The options include:
      - `config`
      - `decorator`
      - `miner-fs-events`
      - `monitors`
      - `statistics`
      - `status`
      - `sandbox`

    See the relevant `man` page for options relevant to the localsearch-3 daemon.

You can set these variables when using `tracker-sandbox`, and when running the
Tracker test suite. Note that Meson will not print log output from tests by
default, use `meson test --verbose` or `meson test --print-errorlogs` to
enable.

You can use `LOCALSEARCH_DEBUG=tests` to see logging from the test harness,
including full log output from the internal D-Bus daemon for functional-tests.
Note that by default, functional tests filter output from the D-Bus daemon to
only show log messages from Tracker processes. Anything written directly to
stdout, for example by `g_print()` or by the dbus-daemon itself, will not be
displayed unless `LOCALSEARCH_DEBUG=tests` is set.

When working with GitLab CI, you can use the
[Run Pipeline dialog](https://gitlab.gnome.org/GNOME/tracker/pipelines/new)
to set the values of these variables and increase the verbosity of the tests in
CI.

## Instrumenting LocalSearch daemons

LocalSearch daemons are usually not started directly, instead they are started
by Systemd or D-Bus. In order to run the indexer fully under e.g. gdb or valgrind,
you will need stop it first, e.g.:

```sh
$ systemd --user stop localsearch-3.service
$ valgrind --leak-check=full --trace-children /usr/libexec/localsearch-3
```

Note that the metadata extractor process is fully managed by the indexer, you
will need to trace both as in the example above.

In some circumstances it is also useful to run as an independent instance while
preserving the indexed data, e.g.:

```sh
$ dbus-run-session perf record /usr/libexec/localsearch-3 --dry-run --no-daemon
```

Note that `--dry-run` will re-index from scratch in an in-memory database,
`--no-daemon` may be used to exit after data is indexed, and `--no-extractor`
can be used to disable metadata extraction from file content.
