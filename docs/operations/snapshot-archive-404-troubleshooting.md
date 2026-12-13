# Troubleshooting snapshot archive HTTP 404 errors

This runbook covers snapshot downloads that fail with an HTTP `404 Not Found` for an individual archive object after earlier parts of a large download have completed.

A 404 means the requested object was not found at the URL that was requested. By itself, it does **not** establish whether the manifest is stale, an archive has not been published, or the URL was constructed incorrectly. Capture the evidence before changing the download or its inputs.

## 1. Preserve the current download state

- Keep the original datadir and download cache intact while investigating.
- Do not delete partial files or cache metadata as a first troubleshooting step.
- Do not switch to a different snapshot manifest halfway through a download.
- Do not run a new download over a datadir that has already been used to produce development blocks. Use a separate, fresh directory for a separate snapshot attempt.

The current snapshot documentation describes manifest pinning for interrupted downloads and notes that an interrupted large archive may need to restart. See the [snapshot download notes](../../bin/base/README.md#download-selection-and-interruptions).

## 2. Record the failing request

Capture the following details from the downloader output and environment:

- Base node binary version and, if built from source, the commit SHA.
- Chain and exact download command (redact credentials and private URLs).
- Snapshot manifest URL or identifier used for the entire attempt.
- Full archive object key or path that returned 404.
- HTTP status, response body, response headers, and request/correlation ID if present.
- Timestamp of the failed request, including timezone.
- Download progress and the names or keys of archives that completed successfully.
- Whether the same object returns 404 on a later retry using the same manifest.

Do not publish JWT secrets, RPC credentials, private keys, or authorization headers in an issue.

## 3. Check the download plan and manifest

For the current unified `base` CLI, inspect the plan before starting a new attempt:

```sh
just devnet snapshot download --dir "$HOME/data/base-snapshot-check" --print-plan-json
```

If the download uses a published manifest, keep its URL fixed while checking the archive references. Confirm that the failing object key is actually referenced by that manifest and that the requested URL is the expected base URL plus the manifest's relative archive path.

If the manifest points to an object that consistently returns 404, report the manifest identifier and missing object key to the snapshot publisher or Base maintainers. Avoid guessing an alternate object name or silently mixing objects from another snapshot.

## 4. Separate source-side failures from local failures

An HTTP 404 is a response from the remote endpoint, so first investigate the requested URL and the manifest reference. Disk exhaustion, filesystem permissions, and local write failures usually produce local I/O errors rather than an HTTP 404; still record available disk space and filesystem errors if the downloader reports more than one failure.

A retry can be useful for a transient publication or propagation issue, but repeated retries against the same manifest and same missing object are not a substitute for checking the manifest reference. Preserve the original error output so maintainers can compare attempts.

## 5. Prepare a useful report

When reporting the problem, include:

1. Base version/commit and chain.
2. The exact command with secrets removed.
3. Manifest URL or a stable manifest identifier.
4. Missing archive key and requested URL (remove private query credentials).
5. HTTP response details and timestamp.
6. Progress before failure and whether retrying the same object changes the result.
7. Whether the download was started in a fresh directory or resumed from an existing cache.

A related report is [base/base#6745](https://github.com/base/base/issues/6745), which describes a snapshot download failing with a 404 for a state archive after substantial progress. Treat it as an example of the symptom, not proof that every 404 has the same cause.

## References

- [Snapshot download selection and interruption guidance](../../bin/base/README.md#download-selection-and-interruptions)
- [Upstream report: snapshot archive returns 404](https://github.com/base/base/issues/6745)
