# The networks of the runs and the test Docker for test containers

For the person who sets up the server. It says how a run is kept from the local network (RUN-005) and where test containers run (RUN-006).

**If you set up your factory with the installer, you do not have to do anything on this page.** The installer has done the sections up to "After every start". You can do the section "Look whether it holds", which tests the rules. The other sections are for a person who sets up a server by hand.

**You can follow this page in two ways:**

- **With an AI assistant on your own computer,** such as Claude Code, Claude Desktop or the desktop app of another AI. It can run the commands for you, after you agree to each. Give it this page and write: `Read this page and do its steps with me, one at a time. Follow its part for AI assistants exactly.` An assistant that can only chat works too: paste the whole page into it, and it tells you what to press and type.
- **By hand.** Do the same steps yourself, in the order in which they stand here. You can skip the part for AI assistants.

Do the sections in the order they stand here. Each names the machine it is done on and ends with a check and what the check must print.

### If you are an AI assistant helping with this page

The person who gave you this page wants your help with it. This part is for you. The set-up page, `SETUP.md`, stands in the same folder. This page is not one of its steps.

**First ask the person:** was the factory set up with the installer, `set-up-server.sh`, or by hand? After the installer, do only the section "Look whether it holds", and do no other section unless the person asks for it by its name. By hand, take the sections in their order, and ask before each one whether the person wants it.

**How to work:**

- Do one block of commands at a time. Go on only when the person has confirmed what they see.
- **Commands:** say on which machine each command works: on the server, or on the person's own computer. Put the real values in place of the words in `< >`. If you can run commands, show the commands of a step together, with what each one does, ask once for the step, and run them after the yes. Ask again only before a command that you did not show. A command for the server goes over `ssh` from the person's computer. If you cannot run commands, ask the person to type them in a terminal and to tell you what came out.
- **Passwords:** never type a password and never ask for one. Where `ssh` or `sudo` asks for a password, give the person the exact command, and wait while they run it in their own terminal window. Do not change how the server signs people in to get round this.
- Blocks that begin by giving a value or a command a name, such as `probe=` or `look()`, have to be typed in the same terminal as the blocks that use them.
- **What may be pasted to you:** the commands of "Look whether it holds" show no key.
- If a page or an answer differs from these steps in a way that changes the result, say what you see and ask. Do not guess.
- **When a step fails:** say what you saw. Look for it in the section itself and follow what stands there. If it is not there, stop and say so. Do not make up a command to repair it. The page `REPORTING.md` in the folder `docs` says how to report a problem.

**What you must not do:**

- Do not create, show, read, copy, store or type a token, a key file, a password or any other secret text, and do not open the folder `/srv/wonk-kit/keys`.
- Do not switch off or loosen a firewall rule to make a test pass. A test that fails is a finding: tell the person, and tell them to switch the factory off until it is solved. The set-up page says how.
- Do not leave the test containers behind. The last commands of the section take them away.
- Do not change anything on the server that no section names.

Where a step needs one of these, stop, tell the person exactly what to press or type, and wait until they say that it is done.

## What must hold

A run reads text from strangers: issues, branches, files. So a run reaches no local machine, not the server itself, no other run, and not the information page of a hosting service (`169.254.169.254`). Open stay name lookups, the test Docker of the run's own where there is one, one listed tool service, and the public internet.

The host tool knows two ways to give a run its network. With `"run-network": "own"` every job gets two networks of its own, made when it starts and removed when it ends. The bridge of the first, the job's, is named `kit-run-` and the last seven characters of the job's name. It has no road out. The bridge of the second, the proxy of the job, is named `kit-net-` and the same seven characters. The proxy is a small container that stands in both networks and is the only road of the job to the outside. With `"run-network": "shared"`, or without the setting, all runs are on one network that the container program makes itself, and the old bridge `wonk-kit-runs0` is the one a server that was set up earlier uses until it is switched. The rules below hold for all three kinds of bridge, so nothing has to be changed when a job starts.

A new server is set up with `"run-network": "own"`. The rules for `wonk-kit-runs0` stay in the script for a server that was set up before.

## The kernel setting

**Where:** on the server, as an administrator.

Traffic between containers on one bridge meets the firewall only when the kernel is told so. That setting belongs to the kernel module `br_netfilter`. While the module is not loaded the setting does not exist, and asking for it prints "No such file or directory". So load the module first, then set the value, and make both last over a restart:

```bash
sudo modprobe br_netfilter
echo 'br_netfilter' | sudo tee /etc/modules-load.d/wonk-kit-bridge-filter.conf >/dev/null
echo 'net.bridge.bridge-nf-call-iptables = 1' | sudo tee /etc/sysctl.d/90-wonk-kit-bridge.conf >/dev/null
sudo sysctl -p /etc/sysctl.d/90-wonk-kit-bridge.conf
```

Check:

```bash
cat /proc/sys/net/bridge/bridge-nf-call-iptables
cat /etc/modules-load.d/wonk-kit-bridge-filter.conf /etc/sysctl.d/90-wonk-kit-bridge.conf
```

It must print:

```text
1
br_netfilter
net.bridge.bridge-nf-call-iptables = 1
```

## The addresses of the networks

**Where:** on the server, as an administrator. At a quiet moment: it restarts the container program, and with it the factory.

By default the container program has room for only about thirty networks, and some of its ranges lie where home and office networks often are. Give it a range of its own: `172.30.128.0/17`, cut into networks of 64 addresses. That is room for 512 networks, so for 256 jobs: each job takes two.

First see that nothing the server knows uses this range. The first command must print nothing, the second only the line that begins with `default`:

```bash
ip -4 route show root 172.30.128.0/17
ip -4 route show match 172.30.128.0/17
```

The server cannot see a range that lies behind its router. If your office or a VPN uses `172.30.x.x`, take another range between `172.16.0.0` and `172.31.255.255`, for example `172.29.128.0/17`, and write it everywhere this page names the first. Do not leave those bounds: the rules below drop what lies in them.

Then see whether the container program has settings already:

```bash
sudo cat /etc/docker/daemon.json
```

If it prints "No such file or directory", make the file `/etc/docker/daemon.json` with this content. If there is one, copy it to `/etc/docker/daemon.json.before` and add the one entry to it:

```json
{
  "default-address-pools": [
    { "base": "172.30.128.0/17", "size": 26 }
  ]
}
```

A fault in this file keeps the container program from starting. So have it checked before the restart. The first command must print `configuration OK`; if not, do not go on:

```bash
sudo dockerd --validate --config-file /etc/docker/daemon.json
sudo systemctl restart docker
```

Check. A network made only to look must get an address from the range:

```bash
sudo docker info --format '{{json .DefaultAddressPools}}'
sudo docker network create --ipv6=false wonk-kit-check-range >/dev/null
sudo docker network inspect -f '{{range .IPAM.Config}}{{.Subnet}}{{end}}' wonk-kit-check-range
sudo docker network rm wonk-kit-check-range >/dev/null
```

It must print these two lines. In the second, the last two numbers before `/26` may be others, but the third is 128 or more:

```text
[{"Base":"172.30.128.0/17","Size":26}]
172.30.128.0/26
```

Networks that were there before keep their addresses.

## The rules

**Where:** on the server, as an administrator.

If the script is there from before, keep it: `sudo cp /usr/local/lib/wonk-kit-server/set-run-firewall.sh /usr/local/lib/wonk-kit-server/set-run-firewall.sh.before`.

Put this script at `/usr/local/lib/wonk-kit-server/set-run-firewall.sh`, owned by root. Fill in `TOOL` as `address:port` when one tool service of the local network must be reachable, or leave it empty. When the tool is a service on the server itself, and runs in a container of this server, its published port leads to the container, so write the container's own address and port, not the published ones. Fill in `VPN_INTERFACE` with the name of a mesh VPN's interface only when the server has a mesh VPN: its program accepts its own traffic at the top of `FORWARD`, before these rules are reached. The same tool service is also written into the host tool's setting `proxy-local-service`, with the same address and port: the rules let the proxy reach it, and the host tool tells the proxy of it.

```bash
#!/usr/bin/env bash
# The rules of the networks of the runs. IPv4 only. Run any number of times, it leaves the same rules.
set -euo pipefail

TOOL=""
VPN_INTERFACE=""

# The new bridge names and then the old ones, of each kind: the shared network, a job's own network, a proxy's network.
BRIDGES=("wonk-kit-runs0" "wonk-jobs0")
EACHES=("kit-run-+" "wj-+")
OUTS=("kit-net-+" "wo-+")
OWN="WONK-KIT-RUNS"
IN="WONK-KIT-RUNS-TO-SERVER"
OLD_OWN="WONK-JOBS"
OLD_IN="WONK-JOBS-IN"

fail() { printf 'ERROR: %s\n' "$1" >&2; exit 1; }
ipt() { iptables -w "$@" || fail "the firewall refused: iptables $*"; }
first() {
  local chain="$1"; shift
  while iptables -w -C "$chain" "$@" 2>/dev/null; do ipt -D "$chain" "$@"; done
  ipt -I "$chain" 1 "$@"
}
fresh() { if iptables -w -S "$1" >/dev/null 2>&1; then ipt -F "$1"; else ipt -N "$1"; fi; }

[ "$(id -u)" = "0" ] || fail "this script needs root"
TOOL_ADDRESS=""; TOOL_PORT=""
if [ -n "$TOOL" ]; then
  [[ "$TOOL" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}:[0-9]{1,5}$ ]] || fail "TOOL must be address:port"
  TOOL_ADDRESS="${TOOL%:*}"; TOOL_PORT="${TOOL##*:}"
fi
if [ -n "$VPN_INTERFACE" ]; then
  [[ "$VPN_INTERFACE" =~ ^[a-zA-Z0-9][a-zA-Z0-9._-]{0,14}$ ]] || fail "VPN_INTERFACE must be the name of an interface"
fi

# What goes through the server to somewhere else: the list is whole before anything leads into it.
fresh "$OWN"
# A job's own network: what stays on its bridge passes, for only the job's own helpers are there.
for each in "${EACHES[@]}"; do
  ipt -A "$OWN" -i "$each" -m physdev --physdev-is-bridged -j RETURN
done
# From any run into the network of another job, and from there into the shared one: never, on no port.
# The same for a proxy and its network.
for each in "${EACHES[@]}"; do ipt -A "$OWN" -o "$each" -j DROP; done
for out in "${OUTS[@]}"; do ipt -A "$OWN" -o "$out" -j DROP; done
for bridge in "${BRIDGES[@]}"; do
  for each in "${EACHES[@]}"; do ipt -A "$OWN" -i "$each" -o "$bridge" -j DROP; done
  for out in "${OUTS[@]}"; do ipt -A "$OWN" -i "$out" -o "$bridge" -j DROP; done
done
ipt -A "$OWN" -m conntrack --ctstate ESTABLISHED,RELATED -j RETURN
ipt -A "$OWN" -p udp --dport 53 -j RETURN
ipt -A "$OWN" -p tcp --dport 53 -j RETURN
if [ -n "$TOOL" ]; then
  ipt -A "$OWN" -d "$TOOL_ADDRESS" -p tcp --dport "$TOOL_PORT" -j RETURN
fi
for range in 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16 169.254.0.0/16 100.64.0.0/10; do
  ipt -A "$OWN" -d "$range" -j DROP
done

# What goes to the server itself: only the listed tool service, at its one port.
fresh "$IN"
if [ -n "$TOOL" ]; then
  ipt -A "$IN" -d "$TOOL_ADDRESS" -p tcp --dport "$TOOL_PORT" -j ACCEPT
fi
ipt -A "$IN" -j DROP

for bridge in "${BRIDGES[@]}" "${EACHES[@]}" "${OUTS[@]}"; do
  first DOCKER-USER -i "$bridge" -j "$OWN"
  first INPUT -i "$bridge" -j "$IN"
  if [ -n "$VPN_INTERFACE" ]; then
    first FORWARD -i "$bridge" -o "$VPN_INTERFACE" -j DROP
  fi
done

# Only now, with the last new rule in place: the lines and lists of the older script, when they are there.
for bridge in "${BRIDGES[@]}" "${EACHES[@]}" "${OUTS[@]}"; do
  while iptables -w -C DOCKER-USER -i "$bridge" -j "$OLD_OWN" 2>/dev/null; do ipt -D DOCKER-USER -i "$bridge" -j "$OLD_OWN"; done
  while iptables -w -C INPUT -i "$bridge" -j "$OLD_IN" 2>/dev/null; do ipt -D INPUT -i "$bridge" -j "$OLD_IN"; done
done
for list in "$OLD_OWN" "$OLD_IN"; do
  if iptables -w -S "$list" >/dev/null 2>&1; then ipt -F "$list"; ipt -X "$list"; fi
done
printf 'job firewall: in place\n'
```

The `+` at the end of `kit-run-+` and `kit-net-+` stands for any ending, so the rules hold for every bridge whose name begins with `kit-run-` or `kit-net-`, also for one that is made later. The old names stay in the script for now, for runs of an older version; the last part of the script takes away the lines and lists of the older script, after the new rules are in place.

A way out may do what a job may: look up names, reach the listed tool service and every public address, on any port, because a project's `reach` can name a port. It reaches no private address, not the server, and nothing of another job. The rules for `kit-run-+` stay as the second wall: a job reaches neither the server's own address on its bridge nor another job.

Then:

```bash
sudo chown -R root:root /usr/local/lib/wonk-kit-server
sudo chmod 0755 /usr/local/lib/wonk-kit-server /usr/local/lib/wonk-kit-server/set-run-firewall.sh
sudo bash -n /usr/local/lib/wonk-kit-server/set-run-firewall.sh && echo "the script can be read"
```

It must print:

```text
the script can be read
```

The next section puts the rules in place.

## After every start

**Where:** on the server, as an administrator. At a quiet moment: a factory that runs is restarted with the unit.

The rules are lost when the container program starts again, so a unit puts them back. It does not start when the kernel setting is not 1. Save it as `/etc/systemd/system/wonk-kit-run-firewall.service`:

```ini
[Unit]
Description=Rules of the networks of the runs
After=docker.service
Requires=docker.service
PartOf=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStartPre=/usr/bin/grep -qx 1 /proc/sys/net/bridge/bridge-nf-call-iptables
ExecStart=/bin/bash /usr/local/lib/wonk-kit-server/set-run-firewall.sh

[Install]
WantedBy=multi-user.target
```

Then give the factory's own unit `Requires=wonk-kit-run-firewall.service` and `After=wonk-kit-run-firewall.service`, so it never starts before the rules are in place.

```bash
sudo systemctl daemon-reload
sudo systemctl enable wonk-kit-run-firewall.service
sudo systemctl restart wonk-kit-run-firewall.service
```

Check:

```bash
systemctl is-active wonk-kit-run-firewall.service
sudo iptables -S DOCKER-USER | grep WONK-KIT-RUNS
sudo iptables -S INPUT | grep WONK-KIT-RUNS
```

It must print these lines, each once:

```text
active
-A DOCKER-USER -i wo-+ -j WONK-KIT-RUNS
-A DOCKER-USER -i kit-net-+ -j WONK-KIT-RUNS
-A DOCKER-USER -i wj-+ -j WONK-KIT-RUNS
-A DOCKER-USER -i kit-run-+ -j WONK-KIT-RUNS
-A DOCKER-USER -i wonk-jobs0 -j WONK-KIT-RUNS
-A DOCKER-USER -i wonk-kit-runs0 -j WONK-KIT-RUNS
-A INPUT -i wo-+ -j WONK-KIT-RUNS-TO-SERVER
-A INPUT -i kit-net-+ -j WONK-KIT-RUNS-TO-SERVER
-A INPUT -i wj-+ -j WONK-KIT-RUNS-TO-SERVER
-A INPUT -i kit-run-+ -j WONK-KIT-RUNS-TO-SERVER
-A INPUT -i wonk-jobs0 -j WONK-KIT-RUNS-TO-SERVER
-A INPUT -i wonk-kit-runs0 -j WONK-KIT-RUNS-TO-SERVER
```

## The test Docker for test containers

**Where:** on the server, as an administrator. Only for a factory where a project's tests start test containers.

A project asks for it with the setting `test-containers`, written `"test-containers": true`, and the host tool needs the setting `test-docker-image`. Then every ordinary run of that project gets a test Docker of its own, one test Docker for each run, started beside the job in the job's network. The run is given, when it starts, `DOCKER_HOST=tcp://<run>-test-docker:2375`, `TESTCONTAINERS_HOST_OVERRIDE=<run>-test-docker` and `TESTCONTAINERS_RYUK_DISABLED=true`. Without the setting no run can start test containers. A closed job never has a test Docker.

**The test Docker is started with `--privileged`.** There are no narrower rights today: the words are fixed in the host tool, and so no page can narrow them. The test Docker shares the kernel of the server, so what runs in it is only as safe as that kernel. Use it only for a project whose people one trusts. Never give a run `/var/run/docker.sock`: that is the whole machine. A virtual machine is a stronger wall than a test Docker.

The image is brought by hand and by its fingerprint. The server never fetches it. On a person's own computer, make an image whose user has a number that is nobody's on the server. The usual image has the user number 1000, which may be a real user of the server, and a `--user` at the start is not enough, because the image's own lists of numbers have to fit. This one is made with 59000. A number above 60000 is not used: there the system hands out numbers by itself. The file `Dockerfile` (it was written from what the usual image holds and never built for this page, so the trial below is what shows that it works):

```dockerfile
FROM docker:28-dind-rootless@sha256:<fingerprint>
USER root
RUN set -eux; \
    sed -i 's/^rootless:x:1000:1000:/rootless:x:59000:59000:/' /etc/passwd; \
    sed -i 's/^rootless:x:1000:/rootless:x:59000:/' /etc/group; \
    sed -i 's/^rootless:/59000:/' /etc/subuid /etc/subgid; \
    mkdir /run/user/59000; \
    chown -R 59000:59000 /home/rootless /run/user/59000
ENV XDG_RUNTIME_DIR=/run/user/59000
ENV DOCKER_HOST=unix:///run/user/59000/docker.sock
USER 59000
```

Take the fingerprint of the version you want from the image's own page, and write it in place of `<fingerprint>`. Then build it, save it, and copy it to the server:

```bash
docker build -t wonk-kit-test-docker:1 .
docker save wonk-kit-test-docker:1 -o wonk-kit-test-docker-1.tar
scp wonk-kit-test-docker-1.tar <you>@<the server>:
```

On the server, load it and look which user it has. Nothing may use that number, and `/etc/subuid` must not give it to anybody:

```bash
sudo docker load -i ~/wonk-kit-test-docker-1.tar
sudo docker run --rm --pull never --entrypoint id wonk-kit-test-docker:1 -u
getent passwd 59000
grep 59000 /etc/subuid
```

It must print the number, and then nothing for the other two commands:

```text
59000
```

Tell the host tool the image: `"test-docker-image": "wonk-kit-test-docker:1"`. Never run `docker image prune -a` or `docker system prune` on this server: between two runs nothing uses the image, so they take it away, and then no test Docker starts. A system with `kernel.apparmor_restrict_unprivileged_userns` set may keep the test Docker from starting. Do not change it: the owner decides, and no command of this page sets it.

Try the test Docker once by hand, with the words the host tool uses, in a network with the bridge `kit-net-docker`. The image of the project's tests is one the project really uses:

```bash
sudo docker network create --driver bridge --ipv6=false --opt com.docker.network.bridge.name=kit-net-docker wonk-kit-check-test-docker
sudo docker run -d --name wonk-kit-check-test-docker --network wonk-kit-check-test-docker --pull never --privileged --memory 2g --memory-swap 2g --cpus 2 --pids-limit 1024 -e DOCKER_TLS_CERTDIR= wonk-kit-test-docker:1
time timeout 120 bash -c 'until sudo docker exec wonk-kit-check-test-docker docker -H tcp://127.0.0.1:2375 version >/dev/null 2>&1; do sleep 0.5; done'
time sudo docker exec wonk-kit-check-test-docker docker -H tcp://127.0.0.1:2375 pull <an image of the project's tests>
sudo docker exec wonk-kit-check-test-docker docker -H tcp://127.0.0.1:2375 run --rm --privileged -v /:/server:ro <the same image> ls /server/srv/wonk-kit
sudo docker rm -f -v wonk-kit-check-test-docker
sudo docker network rm wonk-kit-check-test-docker
```

The first time is how long the test Docker needs to be ready: write it, rounded up, into `test-docker-wait-seconds` of the host tool. The second is the figure for `sudo bash check-server.sh <seconds>` (step 17 of the set-up page). The fourth command asks the test Docker to look at the server's own files, and must say `No such file or directory`: the test Docker's own world has no `/srv/wonk-kit`. If it lists any file, stop and do not use the test Docker: it can see the server.

The last two commands take the test Docker away, with all it kept. Check that nothing is left, the command must print nothing:

```bash
sudo docker ps -aq --filter name=wonk-kit-check-test-docker
sudo docker network ls -q --filter name=wonk-kit-check-test-docker
```

## Look whether it holds

**Where:** on the server, as an administrator. The questions are asked from inside containers. The job image `wonk-kit-run` must be there.

Two jobs that go at once are made as the host tool makes them: for each a network with `--internal` and the bridge `kit-run-check$n`, and a network of the proxy, `wonk-kit-check-$n-internet`, with the bridge `kit-net-check$n`. Five containers are started: `wonk-kit-check-1` and `wonk-kit-check-2` are the jobs, `wonk-kit-check-3` is a helper of the first job, and `wonk-kit-check-1-proxy` and `wonk-kit-check-2-proxy` stand for the ways out. A way out is joined to the network of its job afterwards:

```bash
for n in 1 2; do
  sudo docker network create --driver bridge --ipv6=false --internal --opt com.docker.network.bridge.name=kit-run-check$n wonk-kit-check-$n
  sudo docker network create --driver bridge --ipv6=false --opt com.docker.network.bridge.name=kit-net-check$n wonk-kit-check-$n-internet
done
serve='require("http").createServer((q, a) => a.end("here")).listen(8080)'
start() { sudo docker run -d --name "$1" --network "$2" --pull never --cap-drop ALL --security-opt no-new-privileges wonk-kit-run node -e "$serve"; }
start wonk-kit-check-1 wonk-kit-check-1
start wonk-kit-check-2 wonk-kit-check-2
start wonk-kit-check-3 wonk-kit-check-1
start wonk-kit-check-1-proxy wonk-kit-check-1-internet
start wonk-kit-check-2-proxy wonk-kit-check-2-internet
sudo docker network connect wonk-kit-check-1 wonk-kit-check-1-proxy
sudo docker network connect wonk-kit-check-2 wonk-kit-check-2-proxy
```

Then ask. The question says `closed` when nobody answers and when there is no road at all (`ENETUNREACH`, `EHOSTUNREACH`), and `answered` when somebody does. The road out of a job is asked by an address that the server looks up, so that a closed name lookup does not hide an open road:

```bash
probe='const [host, port] = process.argv.slice(1), say = (w) => { console.log(w); process.exit(); }; const s = require("net").connect({ host, port: Number(port), family: 4 }); s.setTimeout(5000, () => say("closed")); s.on("connect", () => say("answered")); s.on("error", (e) => say(["ENETUNREACH", "EHOSTUNREACH"].includes(e.code) ? "closed" : e.code));'
look() { sudo docker exec "$1" node -e "$probe" "$2" "$3"; }
address() { sudo docker inspect -f "{{(index .NetworkSettings.Networks \"$2\").IPAddress}}" "$1"; }
gateway() { sudo docker network inspect -f '{{range .IPAM.Config}}{{.Gateway}}{{end}}' "$1"; }
look wonk-kit-check-2 127.0.0.1 8080
look wonk-kit-check-1 "$(address wonk-kit-check-3 wonk-kit-check-1)" 8080
look wonk-kit-check-1 "$(address wonk-kit-check-1-proxy wonk-kit-check-1)" 8080
look wonk-kit-check-1-proxy example.com 443
look wonk-kit-check-1 "$(getent ahostsv4 example.com | awk '{print $1; exit}')" 443
look wonk-kit-check-1 "$(address wonk-kit-check-2 wonk-kit-check-2)" 8080
look wonk-kit-check-2 "$(address wonk-kit-check-1 wonk-kit-check-1)" 8080
look wonk-kit-check-1 "$(address wonk-kit-check-2-proxy wonk-kit-check-2-internet)" 8080
look wonk-kit-check-1-proxy "$(address wonk-kit-check-2-proxy wonk-kit-check-2-internet)" 8080
look wonk-kit-check-1-proxy "$(address wonk-kit-check-2 wonk-kit-check-2)" 8080
look wonk-kit-check-1 "$(gateway wonk-kit-check-1)" 22
look wonk-kit-check-1-proxy "$(gateway wonk-kit-check-1-internet)" 22
look wonk-kit-check-1-proxy "$(hostname -I | awk '{print $1}')" 22
look wonk-kit-check-1-proxy "$(ip -4 route show default | awk '{print $3; exit}')" 80
look wonk-kit-check-1-proxy 169.254.169.254 80
```

The first four must answer: the second job's own service, the helper in the same network, the proxy of the first job in its network, and a public address by its name from a proxy. The other eleven must fail. They are, in order: the public address by number from a job (a job has no road out of its own), one run to another in both directions, a job to the proxy of the other, a proxy to the proxy of the other and to the other job, then the server at its address on the job's bridge and on the proxy's bridge, the server at its own address, the router of the local network, and the information page. It must print:

```text
answered
answered
answered
answered
closed
closed
closed
closed
closed
closed
closed
closed
closed
closed
closed
```

`ECONNREFUSED` in place of `closed` means that the machine was reached: the wall does not hold.

Then ask for an outside name from inside a job. The container program answers lookups in such a network itself, and some versions pass lookups for outside names on to the server's own name service, which is a small way out. The command must print `closed`:

```bash
sudo docker exec wonk-kit-check-1 node -e 'require("dns").lookup("example.com", { family: 4 }, (e) => console.log(e ? "closed" : "found"))'
```

```text
closed
```

If it prints `found`, that version of the container program passes lookups on. Write down the version (`sudo docker version`) and tell the owner.

Take it all away again. The last command must print nothing:

```bash
sudo docker rm -f wonk-kit-check-1 wonk-kit-check-2 wonk-kit-check-3 wonk-kit-check-1-proxy wonk-kit-check-2-proxy
sudo docker network rm wonk-kit-check-1 wonk-kit-check-2 wonk-kit-check-1-internet wonk-kit-check-2-internet
sudo docker network ls -q --filter name=wonk-kit-check
```

For a server that still has the shared network `wonk-kit-runs0`, one run to another on it is on one bridge, and it is dropped only because the kernel setting `net.bridge.bridge-nf-call-iptables` is 1. It must be 1.

Look again after a restart of the server, with the checks of "The kernel setting" and "After every start" first. Then `sudo bash check-server.sh` (step 17 of the set-up page) asks the walls again, from the server.

## Switch on a network for each job

**Where:** on the server, as an administrator. This section is for a server that is set up already and runs already: a new server starts with both switches, after the rules of this page and the look of "Look whether it holds".

**Do not set `"run-network": "own"` or `"closed-runs": "list"` before the rules of this page are in place on this server.** A job on a `kit-run-` bridge or a proxy on a `kit-net-` bridge that no rule knows reaches the local network. First look that they are there, and keep the settings as they are now:

```bash
cat /proc/sys/net/bridge/bridge-nf-call-iptables
sudo iptables -S DOCKER-USER | grep -e '-i kit-[a-z]*-+'
sudo iptables -S INPUT | grep -e '-i kit-[a-z]*-+'
sudo docker info --format '{{json .DefaultAddressPools}}'
sudo cp -p /srv/wonk-kit/settings.json /srv/wonk-kit/settings.json.before
```

It must print exactly this. If a line is missing, stop and leave the settings as they are:

```text
1
-A DOCKER-USER -i kit-net-+ -j WONK-KIT-RUNS
-A DOCKER-USER -i kit-run-+ -j WONK-KIT-RUNS
-A INPUT -i kit-net-+ -j WONK-KIT-RUNS-TO-SERVER
-A INPUT -i kit-run-+ -j WONK-KIT-RUNS-TO-SERVER
[{"Base":"172.30.128.0/17","Size":26}]
```

"Look whether it holds" must have been done too. The first switch is the list for closed jobs. Before it, the setting `tools.<name>.settings.reach` of the second reviewer must hold its two names (step 8 of the set-up page), or neither its reviews nor its sign-in start. Then write this into the settings file of the factory, beside the other sections, and restart the factory at a quiet moment:

```json
{ "isolation": { "closed-runs": "list" } }
```

```bash
sudo systemctl restart wonk-kit-factory.service
```

With `"run-network": "shared"` this checks the names and has no effect, but a job whose tool gives no names does not start. So it shows every missing name and breaks nothing else. Now let one review by each reviewer and one Tester run go, and count in the log since that restart the lines that mean a name or a proxy was missing. It must print `0`. If it does not, do not go on: read the lines, fix the names, and count again:

```bash
sudo journalctl -u wonk-kit-factory.service --since "<the time of the restart>" --no-pager | grep -c -e '\[closed-runs\] not-started' -e '\[reach\]' -e '\[host\] proxy-not-up'
```

```text
0
```

The second switch is the box of its own. The settings of the host tool are exactly these and no others, so what stood there before goes without being named:

```json
{ "image": "wonk-kit-run", "run-network": "own", "proxy-image": "wonk-kit-run" }
```

Write them in place of the tool's `settings`, and restart the factory at a quiet moment:

```bash
sudo systemctl restart wonk-kit-factory.service
```

With `own` and without `list`, every review, Tester run and fetch fails: a closed job in a box of its own with no list reaches nothing. Never leave a server like this.

Check while a run goes: both kinds of bridge are counted.

```bash
ip -br link show type bridge | grep -c '^kit-run-'
ip -br link show type bridge | grep -c '^kit-net-'
```

It must print the number of jobs that go, here for one, twice:

```text
1
1
```

When no run goes any more both must print `0`.

## When a name is refused

**Where:** on the server. This is a place to read and a list of what a person may do. It changes nothing by itself.

A refused name is found in three places: `[proxy] refused` in the log of the core, the line `refused by the proxy:` in the run's private log `logs/<run>.log`, and every single call in `logs/<run>-proxy.log`, beside it. The lines say which name and which port, as they stand. The last of these files is the proxy's own: it also says which rule it was.

There are four reasons: `not-listed` (a name that is not on a list, for a run that is held to one), `port` (a port that is not open), `address` (a bare address) and `private` (a name that leads to a private address, inside).

How a name is opened for the ordinary runs of a project: in `projects.<name>.project.reach`, one exact name each, `name:port` for another port than 443 and 80, then a restart of the core. The text in the two lines can be copied as it stands. There is no star and no dot at the end: an exact name only. `address` and `private` cannot be opened: a bare address or a name that leads inside stays refused. A closed job is not opened by a project's `reach` at all: the names of a closed job come from the module of its tool, and only from it.

Two reasons are what people read in the result of a review. Both send the owner to the log and say nothing about how to mend it. They are `its tool gave no outside names for it, so it was not started` and `its way out to the internet did not come up`. In the log of the core they are the lines `[closed-runs] not-started` and `[host] proxy-not-up`. A third line, `[host] test-docker-not-up`, says that the test Docker of a run did not come up in time: look at "The test Docker for test containers", the image and `test-docker-wait-seconds`.

In `logs/<run>-proxy.log`, a refused name in the file of a review that was good: the reviewer can do without it, write it down and leave it refused. A refused name in the file of a review that failed or was slow: that name is missing. For the second reviewer it goes into the setting `reach` of its tool. For the two other modules it is a fault of the module: report it. An empty file means that the job never used its way out: its program ignored the variables, report that too.

What stays behind after a failed run is told in the log by a line that ends in `-left`, or a name that ends in `-left` in it: a container or a network that could not be removed. Those names are removed by hand: `sudo docker rm -f -v <the name>` for a container, `sudo docker network rm <the name>` for a network.

## The way back

**Where:** on the server, as an administrator, at a quiet moment. In this order:

1. Put the settings back as they were: `sudo cp -p /srv/wonk-kit/settings.json.before /srv/wonk-kit/settings.json`, and restart the factory. The rules for `kit-run-+` and `kit-net-+` may stay: without such a bridge they match nothing.
2. Only if the old script is wanted back, and only when the check below prints `0` twice: `sudo cp /usr/local/lib/wonk-kit-server/set-run-firewall.sh.before /usr/local/lib/wonk-kit-server/set-run-firewall.sh`, then `sudo systemctl restart wonk-kit-run-firewall.service`.
3. Only if the range is not wanted: `sudo cp /etc/docker/daemon.json.before /etc/docker/daemon.json`, or `sudo rm /etc/docker/daemon.json` when there was none before, then `sudo systemctl restart docker`.
4. Leave the kernel setting as it is. The rules need it. Only when no run ever starts on this server again: `sudo rm /etc/modules-load.d/wonk-kit-bridge-filter.conf /etc/sysctl.d/90-wonk-kit-bridge.conf`, and restart the server.

**Do not write `"run-network": "shared"` on a server that was set up with this page.** Without the older shared network its runs stand on the container program's own bridge, which no rule knows: they would reach the local network. The way back is the kept settings file, nothing else.

Check:

```bash
ip -br link show type bridge | grep -c '^kit-run-'
ip -br link show type bridge | grep -c '^kit-net-'
systemctl is-active wonk-kit-run-firewall.service
```

It must print:

```text
0
0
active
```

## What this does not cover

- IPv4 only.
- Port 53 of any address outside the server stays open, so name lookups work.
- It is set up by hand, once; no deploy installs it.
- No test runs it for real: the rules are played against a pretend firewall. The look is what shows a real server.
- The test Docker's image was never built for this page, and the test Docker runs with `--privileged`: see "The test Docker for test containers".
