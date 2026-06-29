## Sandbox
This project is used for judge programs submitted by users in ACM-ICPC or OI.</br>
Your hacks or issues are strongly welcomed,please feel free to contact me!</br>
</br>
## Constructure
-----  runner: inner judgement core,it's s organized by a state machine programming model </br>
  ------- include: 3rd library,such as cJSON,clog </br>
----   docker: docker management,such as docker pool,the interactive between docker and runner </br>
----   build\_image:build images,dockerfile </br>
</br>
## Debug:
strace: monitor the used system calls.</br>

## Dependencies & Setup

### System packages
- C runner: `gcc`, `make`, `libseccomp-dev`
- Go manager: `golang-go` (>= 1.22; the docker SDK toolchain bumps to 1.25 automatically)
- Message queue: `redis-server` / `redis-cli`
- Containers: a working Docker daemon (on WSL, enable Docker Desktop WSL integration)

```bash
sudo apt-get install -y gcc make libseccomp-dev golang-go redis-server
```

### Go modules
The Go code is now module-based (`module sandbox`). Dependencies are pinned for
the legacy Docker API v1.40 client:
- `github.com/docker/docker v24.0.7+incompatible`
- `github.com/go-redis/redis v6.15.9+incompatible`
- `github.com/docker/distribution v2.8.2+incompatible`, `github.com/docker/go-connections v0.4.0`

```bash
go mod download        # fetch deps (go.mod / go.sum)
go build ./docker/...  # build the manager
```

### Build C runner
```bash
cd runner && make      # -> runner_FSM_docker.out (static)
```

### Run
```bash
sudo service redis-server start      # broker on :6379
docker build -t ubuntu:sandbox build_images   # judge image
go run ./docker                      # manager: pops "jsonmq" from redis
```
