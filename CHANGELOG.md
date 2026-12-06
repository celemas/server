# Changelog

## [Unreleased](https://codefloe.com/celema/server/compare/0.5.2...HEAD)

No notable changes since the last release.

## [0.5.2](https://codefloe.com/celema/server/src/tag/0.5.2) (2026-12-06)

### Fixed

- A live reload morph keeps what scripts added to the page: the `<style data-vite-dev-id>` elements Vite injects into the head for imported CSS, which the morph removed so the page stayed unstyled until a reload, and attributes scripts set on `<html>`, like a theme class, which fell back to the rendered markup.

## [0.5.1](https://codefloe.com/celema/server/src/tag/0.5.1) (2026-11-06)

### Fixed

- Watch patterns expand every brace group, like `{src,views}/**/*.{php,css}`, and nested ones. Only the first group was expanded before, so such a pattern silently matched no files.

## [0.5.0](https://codefloe.com/celema/server/src/tag/0.5.0) (2026-10-16)

### Breaking Changes

- `Server` takes a pinned FrankenPHP version as its `frankenphp` argument, like `new Server($docroot, frankenphp: '1.12.7')`, instead of a `version` argument. A value that starts with a digit, or with `v` and a digit, is a version; any other is an executable, as before.

### Changed

- Requires `celema/console` 0.7.
- The flags of the `server` command take a `--no-` form, like `--no-open` or `--no-debug`, which overrides a project setting that enables them, and `--watch` and `--companions` override settings that disable them. `--no-watch` and `--no-companions` work as before.

### Added

- `.cserve/config.ini` and `.cserve/config.local.ini` take every option of the `server` command, named without the leading dashes, like `port = 8080`, `worker = true`, or `watch-files[] = 'src/**/*.php'`. The command line overrides them, and they override a run script's arguments, like its `port` and `watch` patterns. `processes` and `worker` only apply when their server runs, so a project can set both. Values of the wrong type are errors that name the file.
- `--worker=0` serves FrankenPHP in classic mode, and so does `worker = false` or `worker = 0` in the project settings. A developer can so switch off the workers that a project's `worker` setting enables, for one run or in `.cserve/config.local.ini`. Negative counts remain errors.
- The project settings also take the run script's arguments that have no option: `route-prefix`, `php`, and `frankenphp`, so projects without a run script can pin a FrankenPHP version, like `frankenphp = 1.12.7`.
- Companion processes in the project settings: `companion.css = 'npx @tailwindcss/cli --watch'`, or one `companion.<name>[]` line per argument. They add to a run script's companions or replace those of the same name, and `companion.<name> = false` removes one.
- `docroot` in the project settings names the public directory that `cserve` serves, for projects whose public directory is not `public/`, `web/`, or `htdocs/`.
- `frankenphp:install` without an argument installs the version that the project's `frankenphp` setting pins, instead of the latest release.
- The `reload` command runs the companions of the project settings and follows `companions = false`, which `--companions` overrides. `--no-companions` works as before.

## [0.4.0](https://codefloe.com/celema/server/src/tag/0.4.0) (2026-10-14)

### Breaking Changes

- Requires `celema/console` 0.6. Run scripts register the commands on the `Runner` directly, `new Runner([new Server($docroot), new FrankenInstall()])`, since the console release removes its `Commands` collection.
- Command-line values that are no integer, like `--port=foo` or `--worker=eight`, are usage errors of the console runner now: they exit with code 2 and the runner's message instead of exit code 1. Ports out of range and counts below one still fail with code 1. Values with a leading sign or surrounding whitespace, like `--worker=+8`, are accepted.

### Changed

- The commands declare their arguments and options as typed parameters, and the terminal width and interactivity come from the console `Io`; `Setup::interactive()` and `Setup::terminalColumns()` are gone.
- The `watch` and `companions` arguments of `Server` and `Reload` declare their types for static analysis, `list<string>|string` and `array<string, list<string>|string>`, so analyzers report invalid values in run scripts before the commands reject them at runtime.

## [0.3.0](https://codefloe.com/celema/server/src/tag/0.3.0) (2026-10-05)

### Added

- `server frankenphp --worker=<count>` runs the requested number of workers for concurrent PHP requests. The count must be a positive integer; bare `--worker` still starts one worker.
- The server downloads FrankenPHP into a cache that all projects share when it finds none, once the user agrees in a terminal. Builds are checked against their published checksum and run once before they are installed. The new `frankenphp:install [<version>]` command, `Celema\Server\FrankenInstall`, downloads a release without starting the server.
- The new `version` argument of `Server` pins the FrankenPHP version from the shared cache. Without a pin, `frankenphp` on `PATH` comes before the newest cached version.
- `server frankenphp` prints the FrankenPHP and PHP versions at startup, and warns about extensions the project's `composer.json` requires that FrankenPHP's embedded PHP lacks.
- The server runs companion processes alongside it, like asset watchers, configured with the new `companions` argument. Their output appears with their names; when one exits, the server keeps running, and they stop with the server, together with the processes they start. `--no-companions` skips them.
- The new `reload` command, `Celema\Server\Reload`, watches files and serves live reload without serving the application, for applications that run elsewhere, like in a container. Its endpoint listens on a fixed port, and with `--admin=<url>`, changes restart the workers of a FrankenPHP served elsewhere through its admin API.
- `vendor/bin/cserve` runs the commands for any PHP application without a run script of its own. It serves the first of `public/`, `web/`, or `htdocs/` with an `index.php`, and runs `server` without a command; a server name as the command, like `cserve frankenphp`, runs that server.
- A project sets its default server in `.cserve/config.ini`, like `server = frankenphp`, and a developer's own `.cserve/config.local.ini` overrides it. Both override a run script's `server` argument.
- Both servers read the project's own PHP settings from the `*.ini` files in `.cserve/php/` of the working directory, after the system's settings and the package's.
- `server builtin --processes=<count>` serves requests concurrently with the given number of PHP server processes through `PHP_CLI_SERVER_WORKERS`. The count must be a positive integer; `--processes=1` also overrides an inherited setting.

### Changed

- **Breaking:** One `server` command serves with the built-in server or FrankenPHP, chosen by its new argument, `builtin` or `frankenphp`, the [project's settings](README.md#project-settings), or the new `server` constructor argument, which defaults to `'builtin'`. `Celema\Server\FrankenPhp` and the `frankenphp` command are removed: run `server frankenphp` instead of `frankenphp`, and register `new Server($docroot, server: 'frankenphp')` instead of `new FrankenPhp($docroot)`, or only `Server` to choose the server on the command line. The `executable` argument is replaced by `php` for the built-in server and `frankenphp` for FrankenPHP. Options of the other server, like `--worker` with the built-in server, are errors instead of being ignored.
- **Breaking:** The default application port of both servers is now `2130` instead of `1983`. The derived live reload port and the standalone `reload` command's default are now `21300` instead of `19830`. Explicitly configured ports are unchanged; update fixed URLs that relied on the old defaults, or set `--port` to retain them.
- **Breaking:** Both servers now watch files and serve live reload by default, including in worker mode. Use `--no-watch` to disable file watching, live reload, and automatic worker restarts. Workers can run without watching; in that case the FrankenPHP admin API stays disabled.
- **Breaking:** Removed `--watch` and `-w`. Remove bare occurrences from command invocations, and replace `--watch=<glob>` or `-w=<glob>` with `--watch-files=<glob>`. Pattern overrides still support repeated options and comma-separated patterns, but do not re-enable watching with `--no-watch`.
- FrankenPHP runs with a generated configuration in classic mode too, instead of its `php-server` command. Responses are compressed with Zstandard or gzip as before, but no longer with Brotli, which not every FrankenPHP build includes.
- Without a `frankenphp` executable, the server looks up FrankenPHP as described above. A configured executable that does not exist is reported by its path.
- A busy application port is reported with a hint that another server may still be running on it, and to choose another port with `--port`.
- A busy `--reload-port` is reported before the server starts, instead of after it started.
- The server starts with a line that names the served address, with the PHP version for the built-in server. The startup messages of the PHP server and FrankenPHP are hidden instead, and `--quiet` with FrankenPHP only reduces live reload output.

### Fixed

- Ctrl+C, or a SIGTERM sent to the command, stops the backend and removes the temporary FrankenPHP configuration, given the `pcntl` extension. The configuration was left in the temporary directory, and a SIGTERM sent to the command alone left the backend running. The command exits with 130 or 143, as shells report a stopped process.
- Stopping the command stops every process of the server, like the forked processes of a PHP server with multiple processes, which kept the port taken. The server runs in its own process group, given the `pcntl` and `posix` extensions, also where they are shared modules, as on Debian.
- The server process no longer inherits the live reload endpoint's listening socket, which kept the live reload port taken when the server outlived the command.
- The built-in server's request log renders the lines of a PHP server that runs multiple processes, for example through an inherited `PHP_CLI_SERVER_WORKERS`. The process ID prefix of these lines left request lines unrendered and connection lines visible.

## [0.2.0](https://codefloe.com/celema/server/src/tag/0.2.0) (2026-10-02)

### Added

- `frankenphp --worker` serves the application with one FrankenPHP worker and implies `--watch`. Changes to watched files other than stylesheets and scripts restart the worker through FrankenPHP's admin API, bound to a random loopback port, before pages update.
- Live reload morphs pages into a freshly rendered copy with Idiomorph when files other than stylesheets and scripts change, which keeps the scroll position, focus, and changed form input. Pages opt out with `<meta name="celema-live-reload" content="reload">`, and a `celema:morphed` event follows each morph. Changed scripts still reload the page.

### Changed

- Live reload morphs pages by default instead of reloading them when files other than stylesheets and scripts change. Pages whose scripts render markup or keep state in the DOM, which a morph would break, keep reloading with `<meta name="celema-live-reload" content="reload">`.
- The default watch patterns include SQL and TPQL files: `**/*.{php,js,css,sql,tpql}`.

### Fixed

- Both commands make OPcache check for changed files on every request. With the default `opcache.revalidate_freq` of two seconds, a request soon after an earlier one could run the previous version of a file that was just saved, which live reload made likely.
- Live reload applies changes to stylesheets that a linked stylesheet imports with `@import`. Only the linked file was fetched anew; the browser kept taking its imports from the cache, for good when they were served as immutable.
- `frankenphp` with a route prefix binds to `--host` and answers requests under every host name. The generated configuration used the host only to match the `Host` header, so the server listened on all interfaces, and requests under another name for the same address, such as `127.0.0.1` for the default `localhost`, got an empty response.

## [0.1.0](https://codefloe.com/celema/server/src/tag/0.1.0) (2026-09-27)

Initial release. The development server was previously part of `celema/core` in the `Celema\Core\Server` namespace.

- `Server` command that serves the application with the PHP CLI's built-in server, with an optional Xdebug session.
- `FrankenPhp` command that serves the application with the `frankenphp` executable in classic mode, with optional verbose Caddy logs.
- Host, port, and route prefix configuration, with a port availability check at startup.
- `--open` option that opens the application in the default browser once it responds.
- Colored request log lines with status, method, duration, and XHR and exception markers, filterable by regex.
- Request log protocol through which the served application reports handled requests and exceptions, inert outside the dev server.
- `--watch` mode with live reload: watched files are polled without Node.js or other external tools, patterns starting with `!` exclude files, pages that include the script from the `CELEMA_LIVE_RELOAD` environment variable reload on changes, and changed stylesheets are swapped in place.
