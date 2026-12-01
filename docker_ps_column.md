You can use the **`--format`** option of `docker ps` to display only specific columns. Docker uses Go templates to customize the output format.

## 1\. Display a single column

Show only container names\:

```
docker ps --format "{{.Names}}"
```



Show only container IDs\:

```
docker ps --format "{{.ID}}"
```



Alternatively, for container IDs, you can simply use\:

```
docker ps -q
```



Show only image names\:

```
docker ps --format "{{.Image}}"
```



## 2\. Display multiple columns

Show container ID, name and status\:

```
docker ps --format "{{.ID}}\t{{.Names}}\t{{.Status}}"
```



Here, `\t` represents a tab separator.

## 3\. Display columns with table headers

Add the `table` keyword to display column headers and automatically align the columns.

```
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"
```



Example output\:

```
CONTAINER ID   NAMES          STATUS         PORTS
3dad903b7ff8   ccm-frontend   Up 13 hours    0.0.0.0:8023->80/tcp
cba1b159e856   ccm-backend    Up 13 hours    0.0.0.0:8013->8013/tcp
8a4eb82e0808   ccm-mysql      Up 13 hours    0.0.0.0:3316->3306/tcp
```



## 4\. All available column placeholders

| Placeholder | Description |
|--------|--------|
| `{{.ID}}` | Container ID |
| `{{.Image}}` | Image name |
| `{{.Command}}` | Startup command |
| `{{.CreatedAt}}` | Creation time |
| `{{.RunningFor}}` | Time since creation |
| `{{.Ports}}` | Exposed and mapped ports |
| `{{.State}}` | Container state |
| `{{.Status}}` | Detailed status and health |
| `{{.Size}}` | Container disk usage |
| `{{.Names}}` | Container names |
| `{{.Labels}}` | Container labels |
| `{{.Label "key"}}` | Specific label value |
| `{{.Mounts}}` | Mounted volumes |
| `{{.Networks}}` | Connected networks |

## 5\. Interactive command generator

Select the columns you want to display and copy the generated command.

---

- [ ] Show table headers \(Current selection unavailable.)

- [ ] Include stopped containers (-a) \(Current selection unavailable.)

[Copy command]

## 6\. Create a permanent alias (recommended)

If you frequently manage Docker containers on your Linux server, you can create a shorter command.

Edit your Bash configuration\:

```
nano ~/.bashrc
```



Add the following line\:

```
alias dps='docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"'
```



Reload the configuration\:

```
source ~/.bashrc
```



Now you only need to execute\:

```
dps
```



## 7\. Permanently change the default `docker ps` format

If you want to customize `docker ps` itself instead of creating an alias, edit the Docker client configuration file\:

```
mkdir -p ~/.docker
nano ~/.docker/config.json
```



Add the `psFormat` property\:

```
{
  "psFormat": "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"
}
```



If the file already contains other configuration properties, preserve them and add `psFormat` to the existing JSON object.

Now execute\:

```
docker ps
```



Docker will automatically display your selected columns. No Docker service restart is required.

**I recommend method 7** if you always want a simplified output, or method 6 if you want to keep both the original and customized output formats.
