# Engine WebSocket Connection Recovery Runbook

This runbook covers one reported failure mode in which `base-consensus` loses its WebSocket connection to the execution client and does not recover after the execution client returns.

It is based on the reproduction and workaround documented in [Base issue #6804](https://github.com/base/base/issues/6804). Treat the issue as the source of truth for affected versions and current maintainer guidance; this runbook does not claim that every WebSocket outage has this cause.

## Symptoms

Look for the following combination:

- The execution client was unavailable for several minutes and has since recovered.
- `base-consensus` repeatedly logs `backend connection task has stopped` or `Failed to insert new payload`.
- The unsafe head stops advancing even though the execution client is healthy again.
- Restarting `base-consensus` restores operation.

A single WebSocket disconnect is not enough to diagnose this failure. Confirm the execution client's health and check whether the consensus client is still making progress.

## Initial checks

1. Check that the execution client process is running and its Engine API endpoint is reachable from the consensus container.
2. Check the consensus logs around the outage for WebSocket reconnect failures, especially messages mentioning exhausted reconnect attempts or a stopped backend task.
3. Check whether the unsafe head is advancing.
4. Record the deployed Base node version, execution RPC URL scheme, and the time and duration of the outage before changing configuration.

## Reported workaround

Issue #6804 reports that switching the Engine API endpoint from WebSocket to HTTP avoids this specific long-lived WebSocket backend failure because HTTP requests do not depend on the same persistent pubsub connection.

The issue identifies the following configuration shape:

```sh
BASE_NODE_L2_ENGINE_RPC=http://<execution-host>:8551
```

The HTTP endpoint must be reachable from `base-consensus`, and the deployment must retain the required JWT authentication configuration.

Before applying this workaround:

- Confirm the HTTP Engine API endpoint is enabled and reachable on the execution client.
- Preserve the deployment's existing JWT secret and authentication settings.
- Apply the change using your normal configuration-management process.
- Restart `base-consensus` only during an approved maintenance or recovery procedure.

Issue #6804 also notes a separate concern: the configured `BASE_NODE_L2_ENGINE_TIMEOUT` / `--l2.timeout` setting may not be wired into the HTTP transport in the versions examined there. Do not assume this setting protects HTTP requests from hanging; verify the behavior in the exact version you deploy.

## Validate recovery

After any recovery action:

- [ ] Confirm the execution client remains healthy.
- [ ] Confirm `base-consensus` no longer emits repeated `backend connection task has stopped` errors.
- [ ] Confirm the unsafe head advances again.
- [ ] Confirm both clients remain connected and synchronized.
- [ ] Record the configuration change and the version tested.

## Escalation and references

If the failure persists, preserve relevant logs and open or update a report with the Base maintainers. Include the Base version, execution RPC scheme, outage duration, reconnect messages, and whether the unsafe head advanced after the execution client recovered.

- [Base issue #6804: WebSocket engine client does not recover after a prolonged execution-client outage](https://github.com/base/base/issues/6804)

This is an operational troubleshooting note, not a statement that the reported issue is fixed or that the HTTP workaround is a permanent replacement for a WebSocket reconnect fix.
