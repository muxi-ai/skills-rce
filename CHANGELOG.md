# Changelog

## 0.20261227.0 - 2026-12-27

### Security
- Skill files and input files can no longer be written outside their own directory. Names that contain a path to another directory are rejected with a 400 error.
- Release binaries are built with the latest Go 1.26 patch release, and `golang.org/x/sys` moves to 0.51.0.

### Changed
- The server binary in the Docker image is built with Go 1.27, and the image now ships the Go 1.27 toolchain. The base image stays on Ubuntu 22.04, because newer Ubuntu releases have no Python 3.11 package.
- Updated `zerolog` to 1.35.1.

### Documentation
- Documented the `env` field for passing secrets to a run, and added a warning not to expose the service to the public internet.
- Added a `docker-compose.yml` for running the server locally.
