# ClickHouse Role

Installs and configures ClickHouse database server with logs database and table.

## Role Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `clickhouse_version` | `22.8.5.29` | ClickHouse package version |
| `clickhouse_packages` | `["clickhouse-common-static", "clickhouse-client", "clickhouse-server"]` | Packages to install |

## Requirements

- Debian/Ubuntu systems
- Internet access for package download

## Example Playbook

```yaml
***
- hosts: clickhouse
  become: true
  vars:
    clickhouse_version: "24.3.2.7"
  roles:
    - role: clickhouse
