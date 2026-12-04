# calibre-swarm

Portainer-managed stack. **Git is the source of truth**; Portainer owns the
deployment and polls this repository for changes.

| | |
|---|---|
| Portainer stack id | 25 |
| Portainer host | ore-dock-110-1 |
| Endpoint | 3 (local swarm 110-1) |
| Swarm | True |
| Live service | calibre-swarm_calibre |
| Git repo | https://github.com/chaseoriginal/calibre-swarm |
| Compose file | `docker-compose.yml` |
| Auto-update poll | every 900s |
| Node | `ore-dock-110-1` (pinned) |
| Ports | 8080 (content server), 8082 (web UI), published in host mode |
| Image | `linuxserver/calibre:v9.18.0-ls433` (pinned) |

## The task is pinned to one node, on purpose

The config volume `calibre-swarm_config` is a Docker **local** scope
volume: it exists on the node that created it, not cluster-wide. The
whole Calibre library lives inside it. Ports 8080 and 8082 are published
in host mode, so they bind on the node running the task too.

The constraint is `node.hostname==ore-dock-110-1`, not
`node.role==manager`. The two happen to select the same node today
because ore-dock-110-1 is the only manager in the 110 swarm - but if
another node is ever promoted, `node.role==manager` would become
ambiguous and the task could reschedule onto a node with no volume. It
would then come up perfectly healthy against an EMPTY `/config`, and the
entire library would be silently gone.

This is the same reasoning that pins `glance-swarm` and `homepage-swarm`
to the same node.

## Files

- `docker-compose.yml` - the deployed compose. It is **derived from the live
  service spec**, not from Portainer's stored copy, so that the redeploy
  triggered by auto-update is a no-op: the same named volumes (by exact
  name), the same binds, and the same environment values.

  Named volumes are declared with an explicit `name:` on purpose. Docker
  Swarm prefixes a plain named volume with the stack name
  (`beets-swarm` + `config` becomes `beets-swarm_config`), so declaring
  `beets-swarm_beets.config` would mount a brand new EMPTY volume on
  redeploy and the service would come up healthy with no data.

- `.env.example` - the variable names Portainer substitutes, values
  redacted. The real values live in the Portainer stack environment and are
  deliberately NOT committed.

## How a change is deployed

1. Edit `docker-compose.yml` and push to `main`.
2. Portainer polls the repo and redeploys automatically.

## Verifying a deployment

```bash
docker service ls --filter name=calibre-swarm_calibre
docker service inspect calibre-swarm_calibre --format '{{json .Spec.TaskTemplate.ContainerSpec.Mounts}}'
```

A healthy stack shows `1/1` and the same volume names as before.
