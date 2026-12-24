# All 103 tools

- **Looks**: it only reads what 1ClickOps already knows.
- **Acts**: it makes a server do something, from a check or a backup to a deploy.
- **Asks first**: it can delete, replace, stop or lock out. The AI app is told to ask you before using it.

## Servers

| Tool | What it is for | Kind |
| --- | --- | --- |
| `list_servers` | List servers | Looks |
| `get_server` | Get a server | Looks |
| `get_server_app_stats` | CPU and memory of each app | Looks |
| `get_docker_disk_usage` | What Docker uses on disk | Acts |
| `docker_cleanup` | Clear Docker's leftovers | Asks first |
| `run_server_check` | Run a check on a server | Acts |
| `run_server_maintenance` | Install or restart on a server | Acts |
| `change_server_access` | Change server sign-in or firewall | Asks first |
| `confirm_server_access_change` | Keep a sign-in or firewall change | Acts |
| `check_reachability` | Can the internet reach the server? | Looks |
| `get_discovered_workloads` | What else runs on the server | Looks |
| `adopt_resource` | Adopt something already on the server | Acts |
| `revoke_adoption` | Revoke an adoption | Acts |
| `request_adopted_logs` | Logs of an adopted container | Acts |
| `list_server_activity` | What was done on a server | Looks |
| `get_ticket` | How did a server action go? | Looks |
| `disconnect_server` | Remove a server from 1ClickOps | Asks first |

## Installing and deploying apps

| Tool | What it is for | Kind |
| --- | --- | --- |
| `list_templates` | List one-click apps | Looks |
| `deploy_app` | Deploy a new app | Acts |
| `deploy_compose_app` | Deploy from a compose file | Acts |
| `deploy_image_app` | Deploy a public image | Acts |
| `answer_settings` | Answer an app's settings question | Acts |
| `get_deploy` | Get a deploy and its logs | Looks |
| `cancel_deploy` | Stop a deploy in progress | Acts |
| `redeploy_app` | Redeploy an app | Acts |
| `rollback_app` | Go back to an earlier version | Asks first |
| `enable_auto_deploy` | Deploy on every push | Acts |
| `get_app_update` | Is a newer version offered? | Looks |
| `update_one_click_app` | Update a one-click app | Acts |
| `list_repositories` | List repositories | Looks |
| `connect_repository` | Connect a private repository | Acts |
| `check_repository_access` | Can the server read a private repository? | Acts |
| `get_build_settings` | Get build settings | Looks |
| `set_build_settings` | Change build settings | Acts |
| `set_release_command` | Set the release command | Acts |
| `set_app_env` | Set environment variables | Acts |

## Running apps

| Tool | What it is for | Kind |
| --- | --- | --- |
| `list_apps` | List apps | Looks |
| `get_app` | Get an app | Looks |
| `start_app` | Start an app | Acts |
| `stop_app` | Stop an app | Asks first |
| `restart_app` | Restart an app | Acts |
| `delete_app` | Delete an app | Asks first |
| `reconcile_app` | Accept what the server reports | Acts |
| `get_resource_limits` | Get memory and CPU limits | Looks |
| `set_resource_limits` | Set memory and CPU limits | Acts |
| `get_copies` | Get how many copies run | Looks |
| `set_copies` | Set how many copies run | Acts |
| `run_command` | Run a command in an app | Asks first |
| `get_command_runs` | Get the last commands run | Looks |
| `list_jobs` | List scheduled jobs | Looks |
| `create_job` | Create a scheduled job | Acts |
| `update_job` | Pause, resume or reschedule a job | Acts |
| `delete_job` | Delete a scheduled job | Asks first |
| `run_job_now` | Run a job now | Acts |

## Staging and previews

| Tool | What it is for | Kind |
| --- | --- | --- |
| `get_staging` | Get the staging environment | Looks |
| `create_staging` | Create a staging environment | Acts |
| `delete_staging` | Remove the staging environment | Asks first |
| `push_staging_live` | Push staging live | Asks first |
| `list_previews` | List pull-request previews | Looks |

## Databases

| Tool | What it is for | Kind |
| --- | --- | --- |
| `create_database` | Create a database | Acts |
| `list_app_databases` | List an app's databases | Looks |
| `attach_database` | Connect a database to an app | Acts |
| `detach_database` | Disconnect a database from an app | Asks first |
| `list_linked_databases` | List linked outside databases | Looks |
| `link_external_database` | Link an outside database | Acts |
| `import_database` | Replace a database's data | Asks first |
| `get_import_status` | Get a database import's progress | Looks |

## Backups

| Tool | What it is for | Kind |
| --- | --- | --- |
| `list_backups` | List backups | Looks |
| `backup_app` | Back up now | Acts |
| `restore_backup` | Restore a backup | Asks first |
| `verify_backup` | Check a backup can be read | Acts |
| `get_backup_check` | Get a backup check's answer | Looks |
| `get_whole_backup_plan` | What 'back up everything' covers | Looks |
| `backup_everything` | Back up everything | Acts |

## Domains and HTTPS

| Tool | What it is for | Kind |
| --- | --- | --- |
| `get_domain` | Get the app's own domain | Looks |
| `set_domain` | Use your own domain | Acts |
| `remove_domain` | Stop using your own domain | Asks first |
| `list_other_domains` | List the app's other addresses | Looks |
| `add_other_domain` | Add another address | Acts |
| `remove_other_domain` | Remove another address | Asks first |
| `get_path_routes` | List the paths sent to other apps | Looks |
| `set_path_routes` | Send paths to another app | Acts |
| `get_https_status` | Is HTTPS working? | Looks |
| `get_server_https` | The server's certificate | Looks |
| `retry_certificate` | Ask for a certificate again | Acts |
| `set_routing` | Choose how apps are reached | Asks first |
| `rotate_tunnel` | Replace the Cloudflare Tunnel | Asks first |
| `set_cloudflare_proxy` | Serve from near your visitors (Cloudflare) | Acts |
| `get_cloudflare_connection` | Is Cloudflare connected? | Looks |
| `list_cloudflare_zones` | Domains in your Cloudflare | Looks |
| `disconnect_cloudflare` | Disconnect Cloudflare | Asks first |

## Health, logs and alerts

| Tool | What it is for | Kind |
| --- | --- | --- |
| `get_app_health` | Is an app OK right now? | Looks |
| `get_app_vitals` | Get an app's vitals | Looks |
| `get_app_metrics` | Get an app's CPU and memory | Looks |
| `get_app_timeline` | Get an app's history | Looks |
| `list_app_incidents` | List an app's outages | Looks |
| `request_app_logs` | Get an app's logs | Acts |
| `get_activity` | What is happening now | Looks |
| `list_alert_channels` | Where alerts go | Looks |
| `add_alert_channel` | Send alerts somewhere | Acts |
| `update_alert_channel` | Pause or resume an alert channel | Acts |
| `remove_alert_channel` | Stop sending alerts somewhere | Asks first |
| `test_alert_channel` | Send a test alert | Acts |
