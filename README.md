# galaxy.ansible.com post-deployment check

Playbook that checks Automation Hub status, and exercises collection & role
install/upload against the Galaxy API.

## What it checks

1. **Status** — fetches the Pulp status endpoint
  - `database_connection`
  - `redis_connection` 
  - `online_workers`
  - `online_api_apps`,
  - `online_content_apps`
2. **Collection download** — downloads a collection artifact
3. **Collection install** — `ansible-galaxy collection install` from the Galaxy server
4. **Role install** — `ansible-galaxy role install` from the Galaxy server
5. **Collection upload** — `ansible-galaxy collection publish`
6. **Role upload** — `ansible-galaxy role import` from a GitHub repo

## Run

```
ansible-playbook -i inventory post-deploy-checks.yml
```


## Collection/Role upload

- set `galaxy_api_key` — your API token from https://galaxy.ansible.com/

To publish a collection, set these two variables in `inventory`:
- `upload_collection_artifact` — path to the built collection `.tar.gz` that will be uploaded

To import a role, set these two variables in `inventory`
- `role_github_user` - github namespace (e.g., `jerabekjiri`)
- `role_github_repo` - github repository (e.g., `ansible-role-hello`)
