# jenkins-mcp

[![CI](https://github.com/rangertaha/jenkins-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/rangertaha/jenkins-mcp/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/rangertaha/jenkins-mcp.svg)](https://pkg.go.dev/github.com/rangertaha/jenkins-mcp)

An [MCP](https://modelcontextprotocol.io) server written in Go for Jenkins. It lets
Claude Desktop, Claude Code, Cursor and other MCP clients list and inspect jobs, trigger
and debug builds, watch the queue, and check nodes and plugins.

This is still a work in progress, tool names and config may change.

* 22 tools in 6 toolsets, which you can turn on or off with `JENKINS_TOOLSETS`
* List tools page with `limit`/`offset` and return `hasMore`
* Console logs and other text output are capped so one call can't fill the model's context
* Job configs, build logs and controller info are also exposed as MCP resources

Docs: https://rangertaha.github.io/jenkins-mcp/

## Requirements

* A Jenkins username and API token (Jenkins user, Configure, API Token, Add new Token)
* [Go](https://go.dev/doc/install) to build from source

## Installation

```sh
go install github.com/rangertaha/jenkins-mcp/cmd/jenkins@latest
```

Or build from source, the binary ends up in `./bin/jenkins`

```sh
git clone https://github.com/rangertaha/jenkins-mcp
cd jenkins-mcp
make build
```

## Configuration

The token is sent with HTTP Basic auth and isn't stored by the server. For local
development, copy `.env.example` to `.env` and the server loads it on startup.

| Variable           | Required | Description |
| ------------------ | :------: | ----------- |
| `JENKINS_URL`      | yes | Base URL of the Jenkins controller |
| `JENKINS_USER`     | yes | Username for the token |
| `JENKINS_TOKEN`    | yes | Jenkins API token |
| `JENKINS_TOOLSETS` | no  | Comma-separated toolsets to enable, or `all` (default) |
| `JENKINS_READONLY` | no  | `true` to hide `jenkins_trigger_build`, `jenkins_stop_build` and `jenkins_cancel_queue_item` |

## Usage

Check your credentials

```sh
export JENKINS_URL=https://ci.example.com JENKINS_USER=alice JENKINS_TOKEN=...
jenkins test
```

Run the MCP server over stdio (this is also what a bare `jenkins` does)

```sh
jenkins mcp
```

Add it to Claude Code (with the `JENKINS_*` variables set in your shell, or pass them with `--env`)

```sh
claude mcp add jenkins -- jenkins mcp
```

See [Configuration](https://rangertaha.github.io/jenkins-mcp/configuration/) for the Claude Desktop config.

The repo also has a `.mcp.json` that runs the server with `go run`, so Claude Code
picks it up when opened in a checkout.

## Tools

| Toolset   | Tools |
| --------- | ----- |
| `jobs`    | `jenkins_list_jobs`, `jenkins_get_job`, `jenkins_get_job_config`, `jenkins_search_jobs` |
| `builds`  | `jenkins_get_build`, `jenkins_trigger_build`, `jenkins_get_build_console`, `jenkins_list_artifacts`, `jenkins_get_artifact`, `jenkins_get_test_results`, `jenkins_get_build_stages`, `jenkins_get_stage_log`, `jenkins_stop_build` |
| `queue`   | `jenkins_list_queue`, `jenkins_cancel_queue_item` |
| `nodes`   | `jenkins_list_nodes`, `jenkins_get_node` |
| `views`   | `jenkins_list_views`, `jenkins_get_view` |
| `plugins` | `jenkins_list_plugins`, `jenkins_system_info`, `jenkins_whoami` |

Resources: `jenkins://info`, `jenkins://job/{+path}/config.xml` and `jenkins://build/{+job}/{number}/console`.

Prompts: `triage_pipeline_failure`, `diagnose_failed_build`, `survey_job`, `triage_queue`,
`compare_builds` and `find_flaky_test`. See [Prompts](https://rangertaha.github.io/jenkins-mcp/prompts/).

## Documentation

[Install](https://rangertaha.github.io/jenkins-mcp/install/), [Configuration](https://rangertaha.github.io/jenkins-mcp/configuration/), [CLI](https://rangertaha.github.io/jenkins-mcp/cli/), [Tools](https://rangertaha.github.io/jenkins-mcp/tools/), [Resources](https://rangertaha.github.io/jenkins-mcp/resources/), [Prompts](https://rangertaha.github.io/jenkins-mcp/prompts/), [Architecture](https://rangertaha.github.io/jenkins-mcp/architecture/), [Development](https://rangertaha.github.io/jenkins-mcp/development/)

## License

[GPL v3](LICENSE)
