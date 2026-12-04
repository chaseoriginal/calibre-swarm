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
| Ports | 8080 (Selkies desktop), 8082 (Calibre API), published in host mode |
| Image | `linuxserver/calibre:v9.18.0-ls433` (pinned) |

## The task is pinned to one node, on purpose

The config volume `calibre-swarm_config` is a Docker **local** scope
volume: it exists on the node that created it, not cluster-wide. It holds
the GUI's own configuration - preferences, the Selkies/X11 session state
and the Calibre server config. Ports 8080 and 8082 are published in host
mode, so they bind on the node running the task too.

The **library** lives in a separate shared volume, `calibre-library`,
which this stack mounts at `/config/Calibre Library` - the Calibre GUI's
default library directory, so the desktop app opens the shared library
with no preference surgery. The same volume is mounted by
`calibre-web-swarm` at `/books`, so metadata edited in this app is
immediately visible in Calibre-Web. See "The shared library" below.

The constraint is `node.hostname==ore-dock-110-1`, not
`node.role==manager`. The two happen to select the same node today
because ore-dock-110-1 is the only manager in the 110 swarm - but if
another node is ever promoted, `node.role==manager` would become
ambiguous and the task could reschedule onto a node with no volume. It
would then come up perfectly healthy against an EMPTY `/config`, and the
entire library would be silently gone.

This is the same reasoning that pins `glance-swarm` and `homepage-swarm`
to the same node. The shared `calibre-library` volume is node-local for
the same reason, so it must live on the node running BOTH this task and
the `calibre-web-swarm` task.

## The shared library

`calibre-library` is a Docker **local** scope volume holding the Calibre
library: `metadata.db` plus one folder per author containing the ebook
files. It is mounted by both Calibre stacks.

Book paths inside `metadata.db` are **relative** to the library root
(`Author/Title (1)`), which is what allows the same volume to mount at a
different path in each container and still resolve the same files.

The library was rebuilt on 2026-12-04 from a legacy Calibre 1.x library on
the NAS share, which modern Calibre cannot read at all. It is on local
disk deliberately: **SQLite cannot run on that CIFS share** (byte-range
locking makes every write fail with `database is locked`), and changing
the mount options for a 125 TB share is not a decision this stack should
make. The NAS is treated as a read-only source to import from.

Full write-up: Confluence page "Calibre + Calibre-Web (110 Network)" in
the IT Space.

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
