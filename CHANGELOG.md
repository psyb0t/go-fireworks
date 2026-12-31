# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.4.0, 2026-12-31

- Removed `ChatCompletionRequestServiceTierSpot` and `CompletionRequestServiceTierSpot`. The `Valid` methods of `ChatCompletionRequestServiceTier` and `CompletionRequestServiceTier` no longer accept "spot". The doc comments now say only "priority" is supported and other values are treated as "default".
- Added `ChatCompletionRequest.CacheControl` and `CompletionRequest.CacheControl` with the new type `PromptCacheControl`. Its `Ttl` field is the union type `PromptCacheControl_Ttl`, with the variants `PromptCacheControlTtl0` (a duration string) and `PromptCacheControlTtl1` (the integer constant `PromptCacheControlTtl1N0`).
- Added `CompletionRequest.ReturnTokenIdsOnly`, which returns numeric prompt logprobs without decoded tokens.
- Added the type `TokenIdLogProbs` and `TokenIdLogProbsFormat` (constant `TokenIdLogProbsFormatTokenIds`). `Choice_Logprobs` gets `AsTokenIdLogProbs`, `FromTokenIdLogProbs` and `MergeTokenIdLogProbs`.
- Added `InternalContent` on `ChatCompletionResponseChoice` and `ChatCompletionResponseStreamChoice`, and `InternalContent.Logprobs`.
- Updated doc comments for `PromptTokenIds`, the Kimi K3 reasoning effort notes and the stream buffer options.

## v0.3.1, 2026-12-11

- Added the `Router` query filter to `GatewayListAccountTokenUsageParams`. `NewGatewayListAccountTokenUsageRequest` sends it as the `router` query parameter.
- Added `GatewayListAccountTokenUsageResponse.FiltersApplied` and the new type `GatewayTokenUsageLaneFilters` (fields `Applied`, `Lane` and `Unsupported`). A lane with unsupported filters has no rows or freshness in the response.
- Added `GatewayTokenUsageRow.Router`.
- Updated the doc comments for `GatewayLaneFreshness.DataThrough`, `GatewayListAccountTokenUsageResponse.Freshness` and `GatewayTokenUsageRow.Model`.
- Raised the Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes the `net/http` vulnerabilities GO-2026-7049, GO-2026-7051 and GO-2026-7052 found by govulncheck. The development image and the setup note in the agent skill use 1.26.12 too.

## v0.3.0, 2026-12-03

- Regenerated from Fireworks spec version 10.90.0. Only `client.gen.go` and `types.gen.go` changed.
- Removed the trail endpoints: `GatewayListTrails`, `GatewayGetTrail`, `GatewayGetTrailMetrics`, `GatewayCreateTrail`, `GatewayUpdateTrail` and `GatewayDeleteTrail`, with their `WithResponse` variants, `New...Request` builders, `Parse...Response` functions and the types `GatewayTrail` and `GatewayTrailMetrics`.
- Removed `GatewayRefreshSessionToken` with its `WithBody` and `WithResponse` variants, `GatewayRefreshSessionTokenRequest` and related types.
- Removed the types `AccountRateLimitMetric`, `ModelKind` and `QueryUsageCostsRequestDimension` with their constants. Usage cost queries now use `GatewayQueryUsageCostsRequestDimension`.
- Removed the regions `GatewayRegionEUICELAND1`, `GatewayRegionUSGEORGIA3` and `GatewayRegionUSOHIO1`.
- Removed the fields `GatewayModel.Tunable`, `GatewayModel.SupervisedFullParameterTunable`, `GatewayModel.RlFullParameterTunable`, `GatewayRlorTrainerJob.DirectRouteHandle`, `GatewaySupervisedFineTuningJob.Nodes`, `GatewayTransformed.Filter` and `ExpireTime` on `GatewayUpdateDeploymentJSONBody`.
- Changed field types: `GatewayOidcConfig.ClientSecret` is now `*string`, and `GatewayGatewayQueryUsageCostsBody` now uses required `StartTime`, `EndTime`, `Scope` and `GroupBy` values instead of pointers, so it is no longer comparable.
- Added endpoints on `Client` and `ClientWithResponses` for user invitations, groups and group members, group usage limit tiers, directory sync setup, provider key binding, deployment tags, checkpoint deletion, throughput reservation requests, PTU deployment capacity checks, DPO job cost estimates, rewards, reward guided fine tuning jobs and reward model training jobs, for example `GatewayCreateGroup`, `GatewayBindProviderKey`, `GatewayCreateReward` and `GatewayCheckPTUDeploymentCapacity`.
- Added matching request builders, parsers, parameter types and response types for the new endpoints.

## v0.2.3, 2026-11-25

- Added the `service_tier` option to Anthropic message requests: the `AnthropicCreateMessageParams.ServiceTier` field with the new type `AnthropicCreateMessageParamsServiceTier` and the constants `AnthropicCreateMessageParamsServiceTierAuto`, `AnthropicCreateMessageParamsServiceTierPriority`, `AnthropicCreateMessageParamsServiceTierSpot` and `AnthropicCreateMessageParamsServiceTierStandardOnly`.
- Added the `spot` service tier value as `ChatCompletionRequestServiceTierSpot` and `CompletionRequestServiceTierSpot`. The `Valid` methods of both enums now accept it.
- Updated the doc comments for `ChatCompletionRequest.ServiceTier` and `CompletionRequest.ServiceTier`: set "priority" for Priority tier or "spot" for Spot.

## v0.2.2, 2026-11-18

- Generated from Fireworks spec version 5.10.0.
- Added the reservations endpoints: `GatewayListReservations`, `GatewayGetReservation` and `GatewayGetAccountAcceleratorUsage`, each with a `WithResponse` variant on `Client` and `ClientWithResponses`, plus the `NewGatewayListReservationsRequest`, `NewGatewayGetReservationRequest` and `NewGatewayGetAccountAcceleratorUsageRequest` builders and matching `Parse...Response` functions.
- Added the types `GatewayReservation`, `GatewayReservationState` (with constants `GatewayReservationStateACTIVE`, `GatewayReservationStateUPDATING`, `GatewayReservationStateDELETING`, `GatewayReservationStateDELETED`, `GatewayReservationStateEXPIRED` and `GatewayReservationStateSTATEUNSPECIFIED`), `GatewayListReservationsParams`, `GatewayGetReservationParams` and the response types for the new calls.
- The new methods are also added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations or mocks of those interfaces need the new methods.
- Raised the Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck. The development image and the setup note in the agent skill use 1.26.11 too.

## v0.2.1, 2026-11-05

- Documentation only. The generated doc comments for `CreateResponseV1ResponsesPost`, `CreateResponseV1ResponsesPostWithBody` and the `CreateResponse.Store` field no longer link to the Fireworks cookbook notebooks, which the upstream spec dropped.

## v0.2.0, 2026-10-28

- The client is generated from the spec Fireworks publishes at `https://docs.fireworks.ai/merged.openapi.yaml`. The Stainless-hosted copy of the spec it used before is no longer publicly readable, so scheduled regeneration had stopped.
- Breaking: the published spec does not include batch jobs, environments, node pools, MCP servers, leaderboards, snapshots, generic deployments, AWS IAM role bindings or `ExecuteRlorTrainStep`, so 56 operations are removed. Get API Key and Update API Key are left out because the spec lists them under a path without the key ID.
- Breaking: request body types are renamed from `GatewayXBody` to `GatewayGatewayXBody`, and `ChatCompletionRequest.Messages` is a `*[]ChatMessage`.
- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.0, 2026-10-16

- Added `fireworks`, a REST client generated with oapi-codegen from Fireworks AI's OpenAPI document (Gateway REST API, spec version 4.27.5, OpenAPI 3.1.0). It covers all 136 paths: accounts, API keys, users, models, datasets, deployments, fine-tuning and batch jobs, and the inference endpoints for chat completions, completions, messages and responses.
- Models are generated into `types.gen.go` and the client into `client.gen.go`.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` reads the current spec URL from the `.stats.yml` of Fireworks AI's Python SDK repo, downloads the spec from Stainless, and regenerates the client. The spec is not committed.
- Added the `go-fireworks` agent skill: `claude plugin install go-fireworks@psyb0t`, `codex plugin add go-fireworks@psyb0t`, `openclaw skills install @psyb0t/go-fireworks`.
