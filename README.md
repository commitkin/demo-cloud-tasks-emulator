# Cloud Tasks emulator compatibility replay

[Commitkin](https://www.commitkin.com) runs downstream tests against library pull requests. This repository runs the existing cloud-tasks-emulator tests for maintainers evaluating [the Cloud Tasks Go module change](https://github.com/commitkin/demo-google-cloudtasks).

The root module comes from [aertje/cloud-tasks-emulator at 48b7461](https://github.com/aertje/cloud-tasks-emulator/tree/48b7461e16b368c897dc315926e640b2acd630c5), the parent of [fix #150](https://github.com/aertje/cloud-tasks-emulator/pull/150). The original MIT license and README.upstream.md are included. We omitted upstream GitHub automation and the separate smoke and conformance modules under test/. Go 1.27.5 added 89 checksums with `go mod download all` for offline testing. We made the already selected cloud.google.com/go/longrunning v1.2.0 explicit as an indirect requirement for both revisions. The generated candidate imports its protobuf package, so the read-only build needs that entry. No existing version, Go source or test changed.

Commitkin runs `go test ./...` on the root module, replacing the required `cloud.google.com/go/cloudtasks v1.19.0` with each locally packaged revision. No live Cloud Tasks service or cloud credentials are used. The separate control changes only internal/server/server.go to [732bc3f](https://github.com/aertje/cloud-tasks-emulator/blob/732bc3f075101d5f9594daf109856400fe6fa1ce/internal/server/server.go). Embedding the generated stub lets the server compile. Calls to the new BatchCreateTasks method receive gRPC Unimplemented.

This is an independent historical replay. Commitkin did not run on [google-cloud-go #20570](https://github.com/googleapis/google-cloud-go/pull/20570). Neither upstream project sponsors this demonstration.
