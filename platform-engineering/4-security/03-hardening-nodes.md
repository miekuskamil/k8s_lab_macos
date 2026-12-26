# Module 4.3: Hardening nodes

> New to a term here, like attack surface or NodeRestriction? The [glossary](../glossary.md#the-practice-cluster-and-the-security-modules) explains every term the security modules use.

**Before this module:** [module 4.2](02-hardening-access-to-the-api.md). No other module covers node hardening, so this module starts from the basics.

Kubernetes runs on Linux machines. If an attacker escapes a container, the node's services, users and credentials are within reach. This module reduces what an attacker can do after reaching a node. It has six tasks here and one in module 4.7, and takes about an hour.

Seccomp and AppArmor protect the node as well, and they live in [module 4.6, task 4](06-runtime-security-and-auditing.md#task-4-a-seccomp-profile) and [module 4.7, task 6](07-kernel-and-host-security.md#task-6-an-apparmor-profile).

## The module in one table

Kubernetes security often focuses on the API. This module looks below it, at the Linux machine running the kubelet. Each task answers a question about that node:

| Question | Tool | Task |
|---|---|---|
| Which services listen, and does the node need them? | `ss`, `systemctl`, `apt-get purge` | 1, 4 |
| Who has root on the node? | `sudo -l`, `/etc/sudoers.d/`, `passwd -l` | 2 |
| What may a kubelet change in the cluster? | NodeRestriction | 3 |
| Who may log in, and how? | `sshd -T` | 5 |
| Which files on the node hold cluster keys? | `grep`, `chmod` | 6 |
| Which kernel code may load at all? | `/etc/modprobe.d/` | module 4.7, task 4 |

## Concept: the node is the last wall

A container is a Linux process with a few restrictions, but it shares the node's kernel with other containers. An attacker may escape through a kernel bug, a privileged pod or a `hostPath` mount. After that, the node's own settings determine what they can reach.

Think of the container as a hotel room and the node as the building. An attacker who climbs out of the room reaches the corridor. A hardened building has locked service doors, no master keys left around, and staff with keys only for their own floor. A poorly protected building gives the intruder access to everything.

The **attack surface** is everything an attacker might use to enter a system or move through it. It includes listening ports, installed packages, services, user accounts, credential files and kernel features. A Kubernetes node needs only a few of these doors: the kubelet, container runtime, CNI agent and SSH for administrators. Other services add risk without helping the node do its job.

**Least privilege** means giving each user, program and credential only the access needed for its job. The rest of this module applies least privilege and a smaller attack surface to services, kernel modules, logins, user accounts, kubeconfig files and the kubelet's identity.

## Concept: services nobody needs

Every listening service accepts network input. A bug or weak setting, such as clear-text passwords, can give an attacker a way in or a way to stay. To reduce this risk, follow four steps:

1. List what listens: `ss -tlnp` shows TCP sockets with the owning process.
2. Find which package owns the program: `dpkg -S /usr/sbin/vsftpd`.
3. Stop and disable the service: `systemctl disable --now vsftpd`.
4. Remove the package: `apt-get purge vsftpd`, so a later reboot or upgrade doesn't bring it back.

Removing the package matters because a disabled service is still installed. A later `apt-get upgrade` or an accidental `systemctl start` could bring it back. In task 1, `ss` shows vsftpd listening on port 21. It is an FTP server, and FTP sends passwords in clear text, so this node does not need it.

An unwanted service may not belong to an installed package. An attacker who gained root might leave a **backdoor**, a hidden way to return. For example, they could copy a program under an ordinary name and use a systemd unit to start it after reboot. These commands trace an open port back to its file:

1. `ss -tlnp` names the process and its PID.
2. `/proc/<pid>/exe` points to the file that really runs, whatever the process calls itself.
3. `systemctl status <pid>` names the unit that started it.

In task 4, the trail leads from a process named `sysmond` to `/usr/local/lib/.sysmon/sysmond`. It is a renamed copy of `socat` that gives anyone connecting on port 4444 a root shell. `dpkg -S` finds no package that owns it, which is a warning sign.

**What this stops.** Removing services stops attacks on software the node never needed, and finding backdoors stops an attacker who already got in once from coming back.

**Exam traps.** Stopping a service does not remove its package. After removing it, check with `ss -tlnp` that the port is closed. A socket-activated unit may keep listening after its service stops.

## Concept: kernel modules

Every container shares the node's kernel, so a bug there can affect them all. The kernel loads **modules**, or extra pieces of kernel code, when needed. For example, opening a socket for DCCP or TIPC can make the kernel load that protocol's module. A process inside a container can trigger the same load. Some kernel attacks have used old, rarely used network protocols that an unprivileged process could request.

The Linux CIS benchmark lists modules that a server does not need and recommends blocking them. A file in `/etc/modprobe.d/` can use two kinds of lines:

| Line | Effect |
|---|---|
| `blacklist dccp` | stops loading by alias, for example when hardware or a socket asks for it. A direct `modprobe dccp` still works |
| `install dccp /bin/false` | replaces the load command with one that fails. Every load fails, direct ones too |

Use both lines. The file blocks future loads, but does not remove a module that is already loaded. Unload that module with `modprobe -r dccp`. Use `modprobe -n -v dccp` to check what a load would do without loading it.

The kind nodes share one kernel with every container on your Mac and may not load modules, so this task runs on a VM, as [module 4.7, task 4](07-kernel-and-host-security.md#task-4-keep-a-kernel-module-out).

**What this stops.** A blocked module stops an unprivileged process from pulling buggy code into the kernel that every pod shares.

**Exam traps.** A module that something uses refuses to unload, and `lsmod` shows its user count in the third column. In the test run, `sctp` had 8 users and stayed, which is why the task picks modules nobody uses. After the fix, a direct `modprobe tipc` failed with `Error running install command '/bin/false' for module tipc: retcode 1`.

## Concept: remote logins

An exam node usually runs `sshd`, the SSH server. It is the main way administrators connect, and so it is also a target for password guessing. Two settings matter most:

1. `PermitRootLogin no` stops direct root logins. Every admin logs in as themselves and uses `sudo`, so the logs show who did what.
2. `PasswordAuthentication no` leaves only keys. A key is a long random secret that never crosses the network, so guessing gets an attacker nowhere.

Ubuntu's `/etc/ssh/sshd_config` starts with `Include /etc/ssh/sshd_config.d/*.conf`. For most settings, sshd keeps the first value it reads. A setting in an included file can therefore take effect before the same setting later in the main file.

**What this stops.** These two lines stop password guessing against the node and stop anonymous root sessions that leave no trace of who acted.

**Exam traps.** An edit to the main file that looks right changes nothing when a drop-in file sets the value first, and in task 5 both lines came from `/etc/ssh/sshd_config.d/10-legacy.conf`. `sshd -T` prints the configuration sshd really uses, which settles the question. Test the syntax with `sshd -t` before a restart, so a typo doesn't lock you out.

## Concept: people on the node

On a Linux node, root has the most access. Ubuntu lets users run commands as root through `sudo`, with access granted in two places:

1. Membership in the `sudo` group.
2. Files under `/etc/sudoers.d/`, which grant rights to single users, sometimes with `NOPASSWD:ALL`, meaning any command without a password.

If a user no longer needs root, keep the account but remove both grants. Removing only one leaves the other in place. If the person has left the team, keep the account files for the audit trail but lock the account with `passwd -l`.

**What this stops.** Fewer root users means fewer accounts whose stolen password or key turns into root on a node, and from there into every container on it.

**Exam traps.** In task 2, the group membership was the obvious grant and a `NOPASSWD:ALL` file in `/etc/sudoers.d/cks-dev` was the hidden one. `sudo -l -U cks-dev` shows the effective rights after the fix, and the test run ended with `User cks-dev is not allowed to run sudo on practice-worker.`

## Concept: kubeconfig files are keys

A **kubeconfig** file tells `kubectl` where the API server is and how to authenticate. Many kubeconfig files contain a client certificate and its private key. Anyone who has that file can act as that user from a machine that can reach the API server.

`/etc/kubernetes/admin.conf` contains a client certificate for a cluster administrator. kubeadm also writes `super-admin.conf`, whose certificate belongs to `system:masters`, a group that skips authorization. Keep both files on the control plane and readable only by root. A copy in a home directory or backup folder is an exposed administrator key.

Kubernetes has no **revocation list** for client certificates, which would let a server reject a certificate before its expiry date. kubeadm certificates last a year, so a leaked certificate keeps working until it expires. Deleting the file prevents future copies but does not disable a certificate someone already copied.

**What this stops.** Removing copies and tightening file modes stops a local user, a backup reader or a container with a `hostPath` mount from picking up cluster admin rights.

**Exam traps.** In task 6, the setup's leaked file let user `cks-ops` answer `yes` to `kubectl auth can-i "*" "*"`, and the search for `client-certificate-data` found two copies: `/home/cks-ops/.kube/config` and `/var/backups/k8s/admin.conf.bak`. The kubelet's own `kubelet.conf` points to certificate files instead of embedding them, so the same search skips it, and you fix its mode separately. In a real incident you would also rotate the cluster's certificate authority so the leaked certificate dies, which is beyond the exam.

## Concept: a stolen kubelet identity

Each kubelet has a client certificate for `system:node:<name>` in the `system:nodes` group, stored in `/var/lib/kubelet/pki/`. The kubelet needs permissions to read pods assigned to its node, including their Secrets and ConfigMaps, and to update their status. Anyone with root access on a node can use that kubelet identity and its permissions.

The important question is how far those permissions reach. If every kubelet could read every Secret, one container escape could expose all of them. Two controls limit the kubelet:

![The kubelet's request passes the Node authorizer, which refuses objects of other nodes, and NodeRestriction, which refuses protected labels, before it reaches etcd](../../docs/diagrams/chapters/cks-node-limits.svg)

1. The kubelet sends a request with its node certificate.
2. The **Node authorizer** checks reads and writes against the node's own pods. A kubelet reads only the Secrets, ConfigMaps and volumes that pods on its own node use, and in 1.37 only its own Node object.
3. The **NodeRestriction** admission plugin checks the object of every write. A kubelet changes only its own Node and the pods bound to it, and never sets labels with the `node-restriction.kubernetes.io/` prefix.

These controls work at different points in the request chain from [module 4.2](02-hardening-access-to-the-api.md#concept-one-request-six-steps). The Node authorizer works at step 2 and checks the verb and target. NodeRestriction works at step 5 and checks the object, such as labels in a Node update.

Administrators use the protected label prefix to schedule sensitive workloads only on trusted nodes. If a kubelet could add one of those labels to its own node, a compromised node could attract the workloads that are meant to avoid it.

**What this stops.** Together, these controls limit a node's root user to the Secrets used by pods on that node, rather than every Secret in the cluster. They also stop a node from claiming it is trusted in order to attract sensitive pods.

**Exam traps.** The test run measured both layers. With NodeRestriction off, the kubelet of `practice-worker` still failed to touch `practice-control-plane`, because the Node authorizer refused the read first with `node 'practice-worker' cannot read 'practice-control-plane', only its own Node object`, which is why one check in task 3 passes even before the fix. But the kubelet set `node-restriction.kubernetes.io/practice=1` on itself without complaint, and with NodeRestriction back the same label failed with `is not allowed to modify labels: node-restriction.kubernetes.io/practice`. Also remove `AlwaysAdmit` when you find it, because that old plugin admits everything.

## The bigger picture: defence in depth on the node

No single control in this module stops every attacker. Together, they make an attack harder at each step. After escaping a container, an attacker should find fewer services, no unnecessary kernel modules, no exposed admin kubeconfig, fewer sudo rights and a kubelet identity limited to its own node. This is **defence in depth**: several independent protections, so one failure does not decide the outcome.

Platform teams often go beyond configuring each node by hand. They build minimal node images, sometimes with an operating system made for containers, such as Talos, which has no package manager or SSH. They replace nodes instead of patching them, so a backdoor is removed with the old node. They also send sudo and SSH logs to a central system, where the records remain even if an attacker deletes local logs.

## Why this way

**Why remove packages instead of only stopping services?** A stopped service remains installed and might be started by an upgrade, reboot script or administrator. Removing the package removes that software from the node.

**Why does Kubernetes use two controls for the kubelet?** Authorization sees the request, not the object. "Update Node practice-worker" looks the same whether it changes a status field or adds a protected label. Admission reads the object, so the protected-label rule belongs there.

**Why not revoke a leaked client certificate?** The API server has no certificate-revocation feature. Short-lived credentials, such as bound tokens and OIDC logins, avoid long exposure. Production clusters therefore keep long-lived client certificates for emergency access only.

**Why block kernel modules if root can load them?** The block also protects against non-root processes, including containers. A socket request can trigger an automatic module load, and the `install` rule blocks that path.

## Task 1: Remove a service nobody needs

**Time budget:** 4 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.3.1
```

**Result**

```text
== setup task 4.3.1
LISTEN 0      32                 *:21               *:*    users:(("vsftpd",pid=68941,fd=3))     
```

> Something on `practice-worker` listens on TCP port 21. Find the program and the package it comes from, stop it for good, and remove the package.

<details>
<summary>Solution</summary>

**Command**

```bash
ss -tlnp | grep ':21 '
```

**Result**

```text
LISTEN 0      32                 *:21               *:*    users:(("vsftpd",pid=68941,fd=3))     
```

**Command**

```bash
dpkg -S /usr/sbin/vsftpd
```

**Result**

```text
vsftpd: /usr/sbin/vsftpd
```

**Command**

```bash
systemctl disable --now vsftpd
```

**Result**

```text
Synchronizing state of vsftpd.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install disable vsftpd
Removed "/etc/systemd/system/multi-user.target.wants/vsftpd.service".
```

**Command**

```bash
apt-get purge -y vsftpd
```

**Result**

```text
...
The following packages were automatically installed and are no longer required:
  libdeflate0 ncurses-term openssh-sftp-server python3-blinker
  python3-cryptography python3-distro python3-httplib2 python3-jwt
  python3-launchpadlib python3-lazr.restfulclient python3-lazr.uri
  python3-oauthlib python3-pyparsing python3-six python3-wadllib spawn-fcgi
  ssh-import-id ssl-cert wget
...
The following packages will be REMOVED:
  vsftpd*
0 upgraded, 0 newly installed, 1 to remove and 8 not upgraded.
...
Removing vsftpd (3.0.5-0ubuntu3.1)…
...
Purging configuration files for vsftpd (3.0.5-0ubuntu3.1)…
...
```

**Command**

```bash
ss -tlnp | grep ':21 '        # prints nothing now
```

**Result**

```text
No output.
```

In the test run, `ss` showed `users:(("vsftpd",pid=41498,fd=3))` on `*:21`, and `dpkg -S` answered `vsftpd: /usr/sbin/vsftpd`. vsftpd is an FTP server, and FTP sends passwords in clear text, so it has no place on a Kubernetes node.

</details>

**Command**

```bash
./lab.sh task check 4.3.1
```

**Result**

```text
== check task 4.3.1
  PASS  nothing listens on TCP port 21
  PASS  the package vsftpd is removed
== task 4.3.1: 2 passed, 0 failed
```

## Task 2: A user with too much power

**Time budget:** 4 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.3.2
```

**Result**

```text
== setup task 4.3.2
```

> On `practice-worker`, user `cks-dev` must keep the account but lose every root right. User `old-admin` left the team: lock the account's password without deleting the user.

<details>
<summary>Solution</summary>

**Command**

```bash
id cks-dev
```

**Result**

```text
uid=1000(cks-dev) gid=1000(cks-dev) groups=1000(cks-dev),27(sudo)
```

**Command**

```bash
gpasswd -d cks-dev sudo
```

**Result**

```text
Removing user cks-dev from group sudo
```

**Command**

```bash
grep -rl cks-dev /etc/sudoers /etc/sudoers.d/
```

**Result**

```text
/etc/sudoers.d/cks-dev
```

**Command**

```bash
rm /etc/sudoers.d/cks-dev
```

**Result**

```text
No output.
```

**Command**

```bash
passwd -l old-admin
```

**Result**

```text
passwd: password changed.
```

**Command**

```bash
sudo -l -U cks-dev
```

**Result**

```text
User cks-dev is not allowed to run sudo on practice-worker.
```

**Command**

```bash
passwd -S old-admin
```

**Result**

```text
old-admin L 2026-11-14 0 99999 7 -1
```

The `grep` finds the second grant, a `NOPASSWD:ALL` line in `/etc/sudoers.d/cks-dev`, which keeps working when you remove only the group membership. In the test run, `sudo -l -U cks-dev` ended with `User cks-dev is not allowed to run sudo on practice-worker.`, and `passwd -S old-admin` showed `L` in the second column.

</details>

**Command**

```bash
./lab.sh task check 4.3.2
```

**Result**

```text
== check task 4.3.2
  PASS  cks-dev is no longer in the sudo group
  PASS  sudo grants cks-dev nothing
  PASS  cks-dev still exists
  PASS  old-admin's password is locked
== task 4.3.2: 4 passed, 0 failed
```

## Task 3: Limit what a kubelet may change

**Time budget:** 6 minutes. **Hosts:** `practice-control-plane`, and `practice-worker` to test.

**Command**

```bash
./lab.sh task setup 4.3.3
```

**Result**

```text
== setup task 4.3.3
    - --enable-admission-plugins=AlwaysAdmit
```

> Someone changed the API server's admission plugins. Restore them so that a kubelet may change only its own Node object and may not set `node-restriction.kubernetes.io/` labels. Remove any plugin that admits everything.

First test with the kubelet's own credentials on `practice-worker`, to see what a stolen node identity gets today:

**Command**

```bash
kubectl --kubeconfig /etc/kubernetes/kubelet.conf label node practice-worker node-restriction.kubernetes.io/practice=1
```

**Result**

```text
node/practice-worker labeled
```

**Command**

```bash
kubectl --kubeconfig /etc/kubernetes/kubelet.conf label node practice-worker node-restriction.kubernetes.io/practice-
```

**Result**

```text
node/practice-worker unlabeled
```

<details>
<summary>Solution</summary>

Then fix the API server's admission plugins on `practice-control-plane`:

**Command**

```bash
grep admission-plugins /etc/kubernetes/manifests/kube-apiserver.yaml
```

**Result**

```text
    - --enable-admission-plugins=AlwaysAdmit
```

**Command**

```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/
```

**Result**

```text
No output.
```

**Command**

```bash
vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

**Result**

```text
No output.
```

The transcript leaves out the editor session.

Change the line to this value:

```yaml
    - --enable-admission-plugins=NodeRestriction
```

`AlwaysAdmit` admits every request, and Kubernetes deprecated it years ago. The default plugins, such as `ServiceAccount` and `LimitRanger`, stay on without being listed. Wait for the API server, then repeat the test on `practice-worker`, where the label command now fails with `is not allowed to modify labels: node-restriction.kubernetes.io/practice`.

</details>

**Command**

```bash
./lab.sh task check 4.3.3
```

**Result**

```text
== check task 4.3.3
  PASS  the API server enables NodeRestriction
  PASS  the API server no longer enables AlwaysAdmit
  PASS  practice-worker's kubelet may not label node practice-control-plane (the Node authorizer already blocks this)
  PASS  practice-worker's kubelet may not set a node-restriction label on itself
== task 4.3.3: 4 passed, 0 failed
```

In the test run, the third check passed even before the fix, for the reason the theory gives.

## Task 4: A listener that hides

**Time budget:** 5 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.3.4
```

**Result**

```text
== setup task 4.3.4
LISTEN 0      5                  *:4444             *:*    users:(("sysmond",pid=71147,fd=5))    
```

> Something on `practice-worker` listens on TCP port 4444. No package owns it. Stop it for good: the process, whatever starts it at boot, and its binary. Leave the system's packages alone.

<details>
<summary>Solution</summary>

**Command**

```bash
ss -tlnp | grep ':4444 '
```

**Result**

```text
LISTEN 0      5                  *:4444             *:*    users:(("sysmond",pid=71147,fd=5))    
```

**Command**

```bash
ls -l /proc/<pid>/exe
```

**Result**

```text
lrwxrwxrwx 1 root root 0 Nov 14 23:49 /proc/71147/exe -> /usr/local/lib/.sysmon/sysmond
```

**Command**

```bash
systemctl status <pid> | head -1
```

**Result**

```text
● sysmon.service - System monitor agent
```

The transcript ran the last two commands with the PID that `ss` printed.

In the test run, `ss` showed `users:(("sysmond",pid=33256,fd=5))`, the link pointed to `/usr/local/lib/.sysmon/sysmond`, and `systemctl status` named `sysmon.service`. The unit file shows what it does, `sysmond TCP-LISTEN:4444,fork,reuseaddr EXEC:/bin/sh`, which is a copy of `socat` handing a root shell to anybody who connects. `dpkg -S /usr/local/lib/.sysmon/sysmond` finds no package, and that is the giveaway.

**Command**

```bash
systemctl disable --now sysmon
```

**Result**

```text
Removed "/etc/systemd/system/multi-user.target.wants/sysmon.service".
```

**Command**

```bash
rm /etc/systemd/system/sysmon.service
```

**Result**

```text
No output.
```

**Command**

```bash
systemctl daemon-reload
```

**Result**

```text
No output.
```

**Command**

```bash
rm -rf /usr/local/lib/.sysmon
```

**Result**

```text
No output.
```

Kill only the process, and `Restart=always` starts it again a moment later. Delete only the binary, and the next boot fails to start it, but the unit stays behind as a clue for the next attacker. So remove all three: the process, the unit and the binary.

</details>

**Command**

```bash
./lab.sh task check 4.3.4
```

**Result**

```text
== check task 4.3.4
  PASS  nothing listens on TCP port 4444
  PASS  systemd knows no sysmon unit any more
  PASS  the binary behind it is gone
  PASS  the socat package stays installed
== task 4.3.4: 4 passed, 0 failed
```

## Task 5: Harden sshd

**Time budget:** 4 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.3.5
```

**Result**

```text
== setup task 4.3.5
permitrootlogin yes
passwordauthentication yes
```

> On `practice-worker`, sshd must refuse root logins and password logins. It must keep running.

<details>
<summary>Solution</summary>

Ask sshd what it uses before you edit anything, then find where each value comes from:

**Command**

```bash
sshd -T | grep -E '^(permitrootlogin|passwordauthentication) '
```

**Result**

```text
permitrootlogin yes
passwordauthentication yes
```

**Command**

```bash
grep -rnE '^(PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

**Result**

```text
/etc/ssh/sshd_config.d/10-legacy.conf:1:PermitRootLogin yes
/etc/ssh/sshd_config.d/10-legacy.conf:2:PasswordAuthentication yes
```

In the test run, both lines came from `/etc/ssh/sshd_config.d/10-legacy.conf`. Change them there to `PermitRootLogin no` and `PasswordAuthentication no`, then test the syntax and restart the service:

**Command**

```bash
sshd -t && systemctl restart ssh
```

**Result**

```text
No output.
```

**Command**

```bash
sshd -T | grep -E '^(permitrootlogin|passwordauthentication) '
```

**Result**

```text
permitrootlogin no
passwordauthentication no
```

`sshd -t` checks the files first, so a typo doesn't leave the node without SSH. On Ubuntu 24.04 the service is called `ssh`, not `sshd`.

</details>

**Command**

```bash
./lab.sh task check 4.3.5
```

**Result**

```text
== check task 4.3.5
  PASS  sshd's effective config says permitrootlogin no
  PASS  sshd's effective config says passwordauthentication no
  PASS  sshd runs, with the new config loaded
== task 4.3.5: 3 passed, 0 failed
```

## Task 6: Admin credentials lying around

**Time budget:** 4 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.3.6
```

**Result**

```text
== setup task 4.3.6
  kubectl auth can-i "*" "*" as cks-ops on practice-worker: yes
```

The setup shows what the leak gives away, which in the test run was `kubectl auth can-i "*" "*" as cks-ops on practice-worker: yes`.

> Somebody copied the cluster's admin kubeconfig onto the worker `practice-worker`. Remove every copy from the node. Keep user `cks-ops`. Also make `/etc/kubernetes/kubelet.conf` readable by root only.

<details>
<summary>Solution</summary>

An admin kubeconfig embeds its certificate as `client-certificate-data`, while the kubelet's own file points to a certificate file instead, so a search for the embedded form finds exactly the copies:

**Command**

```bash
grep -rlsE 'client-certificate-data' /home /root /var/backups /tmp /etc
```

**Result**

```text
/home/cks-ops/.kube/config
/var/backups/k8s/admin.conf.bak
```

**Command**

```bash
rm /home/cks-ops/.kube/config /var/backups/k8s/admin.conf.bak
```

**Result**

```text
No output.
```

**Command**

```bash
chmod 600 /etc/kubernetes/kubelet.conf && chown root:root /etc/kubernetes/kubelet.conf
```

**Result**

```text
No output.
```

In the test run, the search found `/home/cks-ops/.kube/config` and `/var/backups/k8s/admin.conf.bak`. The theory explains why deleting the files is only the first half of a real response, because the certificate inside stays valid until it expires.

</details>

**Command**

```bash
./lab.sh task check 4.3.6
```

**Result**

```text
== check task 4.3.6
  PASS  no file on practice-worker holds the admin client certificate any more
  PASS  user cks-ops still exists
  PASS  /etc/kubernetes/kubelet.conf is 600 and owned by root
== task 4.3.6: 3 passed, 0 failed
```

## Task 7: Kernel modules, on a VM

The kernel module task needs a kernel that belongs to one machine, so it sits in [module 4.7](07-kernel-and-host-security.md#task-4-keep-a-kernel-module-out) as its task 4.

## Clean up

Task 3 restarts the API server twice, once in the setup and once in your fix. `./lab.sh practice reset` also wipes the users, units and packages of tasks 1 to 6.
