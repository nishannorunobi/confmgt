# ansible_project — the Ansible project (playbooks · inventories · roles)

Plain Ansible. It runs inside the confmgt-ansible container, where the ansible-agent runs it, and on any PC with ansible-core installed.
Docker and the agent only add the SSH key from kms and the API.

## The folders

```
ansible.cfg                                       Ansible's settings (default inventory: dev = the developer PC)
inventories/<env>/hosts.yml                       the machines of one environment (dev · test · staging · prod)
inventories/<env>/host_vars/<machine>.yml         how to reach one machine (address, port, user, workspace_root)
inventories/<env>/group_vars/all/<topic>.yml      Ansible's own settings for every machine (e.g. connection)
inventories/test/group_vars/deploy_targets/        WHICH workspace playbooks/machine.yml puts on the deploy_targets (repo · branch · folder)
inventories/<env>/shared/<topic>.yml             SHARED: values used by 2+ projects, once (kms · clock · anthropic · rabbitmq · postgres …)
inventories/<env>/myworkspace/<path>.yml          THE MIRROR: only that project's own values of ~/myworkspace/<path>, one file per real config file
playbooks/<name>.yml                              what can run — the agent finds every file here by itself
roles/<project>/templates/myworkspace/<path>.j2   the real file's shape (its own comments), values from the mirror
roles/<project>/meta/main.yml                    what the project NEEDS first (Ansible role dependencies — run once per play)
roles/start_project/                             the last step of every project role: its targets up (projects.yml)
```

## Deploy — the workspace onto a machine (CONFMGT [6])

```
inventories/dev/hosts.yml    deploy_targets: dev-pc           this PC: git + Docker OFF (your live checkout · Docker from ccc/startup/startup.sh)
inventories/test/hosts.yml   deploy_targets: test-vm          the test VM: git (clone / pull ws_branch) + Docker ON
playbooks/machine.yml         [git] → [Docker] → [kms set up] → the workspace is there                  (run again → changed=0)
playbooks/<project>.yml       ONE block: what it needs first (roles/<project>/meta) → config → its targets up
playbooks/site.yml            EVERYTHING: machine.yml + every project in projects.yml's order, each role once
playbooks/start_custom.yml    PLAIN Ansible, no roles: postgres up (docker compose up -d) · stop_custom.yml = down (compose stop) — run by ccc/startup/start_custom.sh · stop_custom.sh, straight into the ccc container (CONFMGT [7.7])
```
Dependencies (roles/<project>/meta/main.yml, hard needs only): mydocs → mypostgresql_db · mycache · mychannels · myodoo →
mypostgresql_db · every project but workspace → kms. So `mydocs.yml` brings Plane up with all it needs; `kms.yml` only kms.
kms and ccc are never STARTED by Ansible (targets: []): Ansible lives in ccc, and ccc needs kms first — the bootstrap
(ccc/scripts/svcmgt/start_all.sh: docker → portainer → kms → ccc) starts them, then asks ccc to run the playbook.
This PC: `bash ../deploy_on_this_pc.sh` (playbook DEPLOY_PLAYBOOK, default mypostgresql_db) — ccc/startup/startup.sh runs it last
(start-plan target deploy-dev); ccc/startup/startup_start_all.sh sets DEPLOY_PLAYBOOK=site · `bash ../stop_on_this_pc.sh`
(playbooks/stop.yml, reverse order) — shutdown runs it first.
The test VM: `bash ~/myworkspace/test_server/05_deploy_test_vm.sh` — starts the VM + the SSH relay, gives Ansible its key in
the VM, then asks the agent to apply a playbook on `test` with the branch it runs from (it still names `deploy` —
to change to `site`, CONFMGT [7.5]).

## The mirror — the single source of truth, laid out like the workspace

```
inventories/dev/myworkspace/projectspace/platform/mycache/.env.yml                 → ~/myworkspace/projectspace/platform/mycache/.env
inventories/dev/myworkspace/projectspace/platform/mycache/cache-agent/agent.conf.yml → ~/myworkspace/projectspace/platform/mycache/cache-agent/agent.conf
```
A value used by 2+ projects is NOT in the mirror: it lives once in `shared/<topic>.yml`, and the mirrored file refers to it by name:
```
inventories/dev/shared/clock.yml       shared_clock.tz: "America/New_York"
inventories/dev/myworkspace/projectspace/platform/mycache/.env.yml      TZ: "{{ shared_clock.tz }}"
```
Every playbook loads `shared/` first (role `shared`); a new topic = a new file there.

**Ports (CONFMGT [9]):** every published port lives ONCE in `shared/ports.yml` (`shared_ports.<component>`) — the one
topic grouped by kind, so one look shows every port and clashes. Everything refers to it, e.g. `PORT: "{{ shared_ports.cache_agent }}"`.
`bash tests/test_ports.sh`: no two equal · no number typed again · dev and test the same keys.

Find a setting by the path you already know (like the mirror logs in mountspace/logs/myworkspace/…).
Each environment has its own mirror with the same paths and its own values.

| Project | Mirrored files | Playbook | Story |
|---|---|---|---|
| mycache | `.env` · `cache-agent/agent.conf` (TZ · KMS_URL · SECRET_MGT · Anthropic → shared/) | `mycache.yml` (check · apply + restart via its own scripts) | 3.1 · 3.2 · 3.3 |
| mychannels | `.env` · `channel-agent/agent.conf` (RabbitMQ → NEW shared/rabbitmq.yml, owned by mychannels) | `mychannels.yml` (check · apply + restart) | 3.4 |
| mypostgresql_db | `db-agent/agent.conf` (databases, users, password addresses → NEW shared/postgres.yml, owned by mypostgresql_db) | `mypostgresql_db.yml` (check · apply + restart via its stop.sh + start.sh) | 3.5 |
| mydocs (Plane) | `.env` (Postgres · Redis · RabbitMQ → shared/, NEW shared/redis.yml owned by mycache) | `mydocs.yml` (check · apply + restart via ensure_stopped/ensure_running) | 3.6 |
| mylog_analytics | `log-agent/agent.conf` (all three values → shared/) | `mylog_analytics.yml` (check · apply + restart via stop/start) | 3.7 |
| myodoo | `odoo-agent/agent.conf` · `odoo-19/odoo.conf` (INI; database → shared/postgres.yml) | `myodoo.yml` (check · apply + restart Odoo 19 via stop/start --19) | 3.8 |
| agents · workspace-agent | `agents/shared.conf` (ums db → shared/postgres.yml) · `agents/workspace-agent/mcp.conf` | `agents.yml` (restart-agents.sh) · `workspace_agent.yml` (mcp_json_from_kms.sh) | 3.9 |
| workspace | `ccc/scripts/svcmgt/svc_policy.conf` (central SECRET_MGT → shared/kms.yml) | `workspace.yml` (check · apply; nothing to restart) | 3.10 |
| kms · confmgt | `projectspace/platform/kms/dockerspace/.env` · `ccc/confmgt/ansible/dockerspace/.env` · `ansible-agent/agent.conf` | `kms.yml` · `confmgt.yml` (check · apply; NO automatic restart — a message) | 3.11 |

A project joins (one story each): its files in the mirror + their templates + a role listing them + a playbook — no core change.

## Run it

| How | Command |
|---|---|
| through the agent (normal) | `bash ../check_playbook.sh` (dry run) · `bash ../apply_playbook.sh` |
| without Docker | `ansible-playbook -i inventories/test playbooks/ping.yml --private-key <key>` |
