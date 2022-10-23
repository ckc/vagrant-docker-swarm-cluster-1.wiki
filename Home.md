`==> manager: Running provisioner: shell...`
    `manager: Running: inline script`
    `manager: Installing Docker...`
    `manager: # Executing docker install script, commit: 4f282167c425347a931ccfd95cc91fab041d414f`
    `manager: + sh -c apt-get update -qq >/dev/null`
    `manager: + sh -c DEBIAN_FRONTEND=noninteractive apt-get install -y -qq apt-transport-https ca-certificates curl >/dev/null`
    `manager: + sh -c mkdir -p /etc/apt/keyrings && chmod -R 0755 /etc/apt/keyrings`
    `manager: + sh -c curl -fsSL "https://download.docker.com/linux/ubuntu/gpg" | gpg --dearmor --yes -o /etc/apt/keyrings/docker.gpg`
    `manager: + sh -c chmod a+r /etc/apt/keyrings/docker.gpg`
    `manager: + sh -c echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu focal stable" > /etc/apt/sources.list.d/docker.list`
    `manager: + sh -c apt-get update -qq >/dev/null`
    `manager: + sh -c DEBIAN_FRONTEND=noninteractive apt-get install -y -qq --no-install-recommends docker-ce docker-ce-cli containerd.io docker-compose-plugin docker-scan-plugin >/dev/null`
    `manager: + version_gte 20.10`
    `manager: + [ -z  ]`
    `manager: + return 0`
    `manager: + sh -c DEBIAN_FRONTEND=noninteractive apt-get install -y -qq docker-ce-rootless-extras >/dev/null`
    `manager: + sh -c docker version`
    `manager: Client: Docker Engine - Community`
    `manager:  Version:           20.10.20`
    `manager:  API version:       1.41`
    `manager:  Go version:        go1.18.7`
    `manager:  Git commit:        9fdeb9c`
    `manager:  Built:             Tue Oct 18 18:20:23 2022`
    `manager:  OS/Arch:           linux/amd64`
    `manager:  Context:           default`
    `manager:  Experimental:      true`
    `manager:`
    `manager: Server: Docker Engine - Community`
    `manager:  Engine:`
    `manager:   Version:          20.10.20`
    `manager:   API version:      1.41 (minimum version 1.12)`
    `manager:   Go version:       go1.18.7`
    `manager:   Git commit:       03df974`
    `manager:   Built:            Tue Oct 18 18:18:12 2022`
    `manager:   OS/Arch:          linux/amd64`
    `manager:   Experimental:     false`
    `manager:  containerd:`
    `manager:   Version:          1.6.8`
    `manager:   GitCommit:        9cd3357b7fd7218e4aec3eae239db1f68a5a6ec6`
    `manager:  runc:`
    `manager:   Version:          1.1.4`
    `manager:   GitCommit:        v1.1.4-0-g5fd4c4d`
    `manager:  docker-init:`
    `manager:   Version:          0.19.0`
    `manager:   GitCommit:        de40ad0`
    `manager:`
    `manager: ================================================================================`
    `manager:`
    `manager: To run Docker as a non-privileged user, consider setting up the`
    `manager: Docker daemon in rootless mode for your user:`
    `manager:`
    `manager:     dockerd-rootless-setuptool.sh install`
    `manager:`
    `manager: Visit https://docs.docker.com/go/rootless/ to learn about rootless mode.`
    `manager:`
    `manager:`
    `manager: To run the Docker daemon as a fully privileged service, but granting non-root`
    `manager: users access, refer to https://docs.docker.com/go/daemon-access/`
    `manager:`
    `manager: WARNING: Access to the remote API on a privileged Docker daemon is equivalent`
    `manager:          to root access on the host. Refer to the 'Docker daemon attack surface'`
    `manager:          documentation for details: https://docs.docker.com/go/attack-surface/`
    `manager:`
    `manager: ================================================================================`
    `manager:`
`==> manager: Running provisioner: shell...`
    `manager: Running: inline script`
    `manager: Swarm Init...`
    `manager: Error response from daemon: manager stopped: failed to listen on remote API address: listen tcp 10.100.199.200:2377: bind: cannot assign requested address`
    `manager: Error response from daemon: This node is not a swarm manager. Use "docker swarm init" or "docker swarm join" to connect this node to swarm and try again.`
    `manager: Unable to find image 'manomarks/visualizer:latest' locally`
    `manager: docker: Error response from daemon: pull access denied for manomarks/visualizer, repository does not exist or may require 'docker login': denied: requested access to the resource is denied.`
    `manager: See 'docker run --help'.`
`The SSH command responded with a non-zero exit status. Vagrant`
`assumes that this means the command failed. The output for this command`
`should be in the log above. Please read the output to determine what`
`went wrong.`