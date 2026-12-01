You can stop and remove the three `construction_contract_mgmt_oc` containers to release their occupied ports, without affecting the `construction_contract_mgmt_gpt` MySQL container.

## 1. Identify the containers to remove

| Container ID | Container name | Occupied host port |
|---|---|---:|
| `1aa959a669eb` | construction_contract_mgmt_oc-nginx-1 | 8014 |
| `0e546a1795b6` | construction_contract_mgmt_oc-backend-1 | 8024 |
| `30b462f9f5ee` | construction_contract_mgmt_oc-mysql-1 | 3346 |

## 2. Method 1: Stop and remove containers manually

First, stop the three containers:

```bash
docker stop 1aa959a669eb 0e546a1795b6 30b462f9f5ee
```

Then remove them:

```bash
docker rm 1aa959a669eb 0e546a1795b6 30b462f9f5ee
```

Alternatively, you can stop and remove them in a single command:

```bash
docker rm -f 1aa959a669eb 0e546a1795b6 30b462f9f5ee
```

However, graceful stopping before removal is preferable, especially for MySQL.

## 3. Method 2: Use Docker Compose (recommended)

Judging from your container naming convention, these containers appear to belong to the same Docker Compose project.

You can remove the entire project using:

```bash
docker compose -p construction_contract_mgmt_oc down
```

Run this from the corresponding project's directory containing the Compose configuration file.

This will:

- Stop all containers belonging to the project.
- Remove the project's containers.
- Remove the project's non-external Docker networks.
- Release the occupied host ports.
- Preserve Docker images and named database volumes by default.

**This is the method I recommend for your project.**

## 4. Verify that the containers have been removed

```bash
docker ps -a --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"
```

Your `construction_contract_mgmt_gpt-mysql-1` container should remain running normally.

## 5. Verify that the ports have been released

On your Linux system, execute:

```bash
sudo ss -ltnp | grep -E ':(8014|8024|3346)\b'
```

If there is no output, none of these ports has a listening TCP socket at the time of the check.

## 6. Understand the different removal commands

| Command | Stops containers | Removes containers | Removes named volumes | Releases ports |
|---|:---:|:---:|:---:|:---:|
| `docker stop` | Yes | No | No | Yes |
| `docker rm` | No | Yes | No | Already released |
| `docker rm -f` | Yes | Yes | No | Yes |
| `docker compose stop` | Yes | No | No | Yes |
| `docker compose down` | Yes | Yes | No | Yes |
| `docker compose down -v` | Yes | Yes | Yes* | Yes |

\* Excluding external volumes.

**Warning:** Do not use `docker compose down -v` unless you also intend to permanently delete the project's managed database volumes and their MySQL data.

For your current requirement, ordinary `docker compose down` is sufficient.
