# Snapshot Download Diagnostics

> Contributor draft for review. This guide describes information to collect when a Base node snapshot download fails. It is not an official recovery procedure and does not assume that every failure has the same cause.

## Before retrying

A long snapshot download can fail for different reasons: an archive may be unavailable, a connection may time out, local storage may run out of space, or a resumed download may be using stale metadata. Capture the failure before changing or deleting the data directory.

Record:

- Base node binary version and, if available, the source commit.
- Operating system, filesystem, and available disk space.
- The exact download command and relevant configuration (remove credentials and private paths).
- Snapshot identifier or block height shown in the logs.
- The archive name or object path that failed.
- HTTP status or transport error, complete error chain, and timestamp.
- Whether the same archive fails on every retry.
- Whether a restart resumes the same snapshot or selects a different snapshot set.

## Classify the failure

| Symptom | Information to preserve | What it may help distinguish |
| --- | --- | --- |
| HTTP 404 for a specific archive | Full object URL, snapshot identifier, archive name, timestamp | Missing object, stale snapshot metadata, or publication/retention timing |
| HTTP 5xx | Status, response text if available, timestamp, retry count | Temporary server-side failure |
| Timeout or connection reset | Endpoint, elapsed time, retry count, network environment | Network instability or a slow/ interrupted transfer |
| Disk full or write error | Free bytes, free inodes, filesystem and exact local path | Local storage capacity or filesystem constraints |
| Checksum or decompression error | Archive name, expected and actual checksum if logged, complete error | Incomplete, corrupted, or mismatched archive data |
| Resume restarts from an earlier point | Progress before and after restart, snapshot identifier, resume-related logs | Whether progress metadata is retained and reused |

These are diagnostic categories, not conclusions about the cause of a particular incident.

## Safe investigation sequence

1. **Preserve the logs.** Save the complete output from the first failure through the final retry. Keep timestamps and the failing archive path intact.
2. **Check local capacity.** Confirm free disk space and inodes on the filesystem holding the data directory. Check that the node process can write to it.
3. **Check the exact remote object.** If the error includes an HTTP URL, record its status and timestamp. Avoid repeatedly requesting an unavailable object in a tight loop.
4. **Compare retries.** Note whether the failing archive and snapshot identifier remain unchanged, or whether the downloader switches to a newer snapshot set.
5. **Protect resumable state.** Do not delete the data directory or resume metadata as an initial troubleshooting step. If testing a clean download is necessary, use a separate data directory so the original evidence remains intact.
6. **Escalate with a minimal report.** Include the version, exact command, snapshot identifier, failing archive, complete error, retry behavior, and local storage checks. Redact tokens, credentials, and private infrastructure details.

## Example issue report

Use this template when reporting a reproducible failure:

```text
Base node version / commit:
Operating system and filesystem:
Download command (redacted):
Snapshot identifier / block height:
Failing archive or object path:
First failure timestamp (UTC):
HTTP status or transport error:
Complete error chain:
Does the same archive fail on each retry?
Does restart resume the same snapshot set?
Free disk space and inodes:
Relevant log excerpt:
```

## Questions for maintainers

When investigating a reported missing archive, it may be useful to clarify:

- How does the downloader determine which snapshot manifest or archive set is current?
- Are snapshot manifests and their referenced objects published atomically, or can an archive temporarily be unavailable?
- What retry behavior is appropriate for a missing object versus a transient server error?
- How should resumable state behave if the selected snapshot set changes between attempts?
- Which log fields should operators include so a missing-object report can be diagnosed without exposing private information?

## Related report

The diagnostics above are intended to help collect reproducible evidence for reports such as [base/base issue #6745](https://github.com/base/base/issues/6745). They do not prescribe a workaround for that specific incident.
