# Docker usage

## Container naming, ownership and cleanup

Apply these rules to new, authorized Docker workloads. Preserve existing names, wrapper contracts, access restrictions and stricter cleanup rules. Do not restart or rename existing containers to adopt this policy.

- Use `knowledge-base` as the default prefix. For persistent standalone services without an existing convention, use `knowledge-base-<service>`. Use lowercase letters, digits and hyphens for new standalone names. Set an explicit name instead of accepting a random Docker name.
- For new temporary jobs without an established wrapper naming scheme, use `knowledge-base-<purpose>-<run-id>` and generate a fresh random run ID of at least eight hexadecimal characters. Distinguish parallel jobs by role or ID. On a collision, choose a fresh ID or stop and inspect the existing owner.
- For Compose, set a stable project name explicitly and use service DNS. Let Compose name replicas. Keep fixed `container_name` values only for established integrations. For Swarm, name the service and let Swarm name its tasks.

Set the following runtime labels on new containers. Apply them through Compose service labels or the Swarm task template as appropriate. Retain existing ownership labels. Keep names and label values free of secrets, personal data and private infrastructure details.

| Label | Value |
| --- | --- |
| `io.angelizer.repository` | Repository slug |
| `io.angelizer.creator` | Tool or role, such as `pi-agent` |
| `io.angelizer.purpose` | Service or job purpose |
| `io.angelizer.lifecycle` | `temporary` or `persistent` |
| `io.angelizer.run-id` | Full non-secret run or deployment ID |
| `io.angelizer.created` | UTC creation timestamp in RFC 3339 format |

Use `--rm` for standalone temporary jobs where supported. Arrange cleanup on completion, failure and cancellation unless retention is explicitly requested. Before stopping, replacing or deleting a container, verify the target engine, captured immutable ID and ownership metadata against the creating run. A name or prefix alone is insufficient. Leave ambiguous resources untouched and report them. Use the owning orchestrator for managed services.
