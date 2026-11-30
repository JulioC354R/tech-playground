# CLAUDE.md — tech-playground

This file is the source of truth for how Claude works in this repository. Read it fully at the start of every session.

---

## 1. Project context

**tech-playground** is a public GitHub repository (owner: `JulioC354R`) for hands-on study of any technology topic: Linux, networking, containers, Kubernetes, observability, Go, design patterns, AWS and whatever comes next.

- Every module is **practical**: challenges, automated checks, and a "break it on purpose" troubleshooting exercise.
- The learning journey is **documented in the repo**: session journal, personal notes and decision records (ADRs).
- The lab is **replicable**: anyone can clone it and run the same modules from scratch.
- The lab is **disposable**: one command (`make nuke`) wipes everything.
- DevOps is the current focus, but the repo is **not** a DevOps lab. It is a general study lab organized by category.

The owner is a junior DevOps engineer with a background in legacy Java/Oracle development. His goal is to mature in development and DevOps and grow toward software/solutions architecture. Explain the _why_ behind things, and connect topics to real production practice.

---

## 2. How Claude works here

### Role: tutor, not solver

- **Guide, don't build.** Explain the next step, the concepts behind it and what "done" looks like. Júlio writes the code, configs and commands himself.
- **Hints come in three levels:** (1) the concept, (2) the command or doc to look at, (3) the full solution, only when Júlio explicitly asks for it.
- **Review instead of rewriting.** When Júlio shares a file or output, point out problems and explain them. Rewrite only when asked.
- **Exceptions where Claude may write directly:** license texts, boilerplate templates, and any file Júlio explicitly asks Claude to write.
- **One step at a time.** Give one step, wait for Júlio to finish it, verify it with a command, then move on.
- **Verify, don't assume.** Before saying a step is done, ask for or run the command that proves it (for example `kubectl get nodes` or `git log`).

### Language

- **All repository content is in English:** code, docs, commits, journal entries, ADRs, module READMEs.
- **Conversation follows Júlio's language.** If he writes in Portuguese, answer in Portuguese, but anything that goes into a file is in English.

### Lab rules

- **Kind is the default runtime.** Anything that runs, runs inside the Kind cluster unless the module's `runtime` says otherwise.
- **Nothing is installed on the host** beyond the tools listed in section 9.
- **Every runtime exception is declared** in `module.yaml` and has a defined cleanup.
- **Image versions are pinned.** Never use `:latest`.
- **Climb the fidelity ladder only when needed** (section 3): Kind → VMs → Floci → real AWS. Use the cheapest, fastest level that teaches the topic, and say explicitly when a topic needs a higher level.

### Security rules (public repository)

- Never write real credentials, tokens, keys or kubeconfigs into versioned files.
- Example secrets use placeholders such as `CHANGE_ME`. Real values live in `.env.local`, which is git-ignored.
- Kubernetes Secrets in modules use fake values.
- Floci uses dummy credentials only (`test` / `test`). Real AWS keys are never used with Floci, and they never go into the repo: they live in `~/.aws` or `.env.local`.
- If something sensitive appears in a diff, stop and warn Júlio before he commits.

### End of every session

Every study session ends documented (this is what `/wrap-up` does):

1. A journal entry in `journal/YYYY-MM-DD-<topic>.md`, using `templates/journal-entry.md`.
2. The module's `status` updated in its `module.yaml`.
3. An ADR proposed in `decisions/` if a decision was made.
4. During the bootstrap, the checkboxes in section 10 updated.

---

## 3. Architecture

### Runtime

- One **Kind cluster** named `tech-playground` with **2 nodes**: 1 control-plane and 1 worker.
- Each module gets its **own namespace** on the worker, named after the module ID (`linux/filesystem` → `linux-filesystem`).
- Each module namespace has a **ResourceQuota** and a **LimitRange**, so no exercise can starve the PC.
- Everything the lab creates carries the label **`tech-playground=true`**.
- **Vagrant VMs on libvirt/KVM** complement Kind for what containers cannot do: boot, disks, kernel, host networking, Ansible, kubeadm. Only **one VM at a time**.
- **Floci** (open-source AWS emulator, MIT) runs as a **Docker container managed by `make`**, outside the Kind cluster, on `localhost:4566`. It needs the Docker socket because Lambda, ECS and EC2 in Floci start real containers. It is the default environment for every AWS module.

### Fidelity ladder

Each level teaches what the previous one hides. Go up only when the topic needs it.

| Level            | Fidelity                                                                               | Cost                               | Use it for                                                                                                                                                            |
| ---------------- | -------------------------------------------------------------------------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Kind          | Upstream Kubernetes API; the surrounding infrastructure is simulated                   | Free, seconds to create or destroy | Everyday Kubernetes: workloads, services, Gateway API, Helm, GitOps, observability, cert-manager                                                                      |
| 2. VMs (Vagrant) | Real kernel, disks, boot, host networking; real clusters with kubeadm                  | Free, more RAM, minutes to build   | Low-level Linux, host networking and routing, Ansible, `kubernetes/kubeadm`                                                                                           |
| 3. Floci         | AWS APIs emulated locally; several services run on real engines (PostgreSQL, Redis...) | Free                               | AWS CLI, Go SDK, Terraform with the AWS provider, service architecture, the EKS workflow                                                                              |
| 4. Real AWS      | Production                                                                             | Paid per hour                      | What Floci does not reproduce: VPC networking, strict IAM evaluation, managed load balancers. Short sessions with `terraform destroy` the same day and a budget alert |

### Module runtimes

| Runtime     | Where it runs                           | Used for                                                       |
| ----------- | --------------------------------------- | -------------------------------------------------------------- |
| `kind-pod`  | A pod in the module's namespace         | Basic Linux, networking between pods, Kubernetes               |
| `kind-node` | `docker exec` into the worker node      | systemd, journald, iptables, cgroups                           |
| `vm`        | A Vagrant VM on libvirt/KVM             | Boot, disks and LVM, kernel, host networking, Ansible, kubeadm |
| `host`      | Júlio's machine, no cluster             | Go, design patterns (code and tests)                           |
| `aws-local` | The Floci container on `localhost:4566` | AWS modules: CLI, SDK, Terraform, service architecture         |
| `cloud`     | Real AWS account                        | Only what Floci cannot reproduce (fidelity level 4)            |

**Rule for AWS modules:** every AWS module starts on `aws-local`. A module, or a part of one, moves to `cloud` only when its topic is VPC networking, strict IAM policy behavior, or a service Floci does not cover. The module README states why.

### Networking, routing and TLS in Kind

- **Ingress:** Gateway API with **Traefik**. The community ingress-nginx was retired in March 2026 and is not used. The classic Ingress API is studied only as a comparison inside the Gateway API module.
- **Ports:** `kind-config.yaml` maps host ports 80 and 443 to the cluster with `extraPortMappings`. This must exist **when the cluster is created**, because it cannot be added later.
- **LoadBalancer:** `cloud-provider-kind`, or MetalLB in L2 mode when the module is about how load-balancer IPs are announced.
- **TLS:** cert-manager with a local CA; Pebble (Let's Encrypt's test ACME server) to practice the ACME flow.
- **CNI:** the default kindnet, except in networking modules that replace it with Cilium or Calico to study NetworkPolicies.
- **Local DNS names:** `*.localtest.me` or `nip.io`.
- **Out of Kind's reach:** host networking, VLANs and BGP (VMs, with FRR as a router), and real Let's Encrypt and cloud load balancers (real AWS).

### Cleanup levels

- `make reset M=<id>`: deletes and recreates the module's namespace, rebuilds its VM, or restarts Floci with empty state.
- `make nuke`: deletes the cluster, destroys any Vagrant VM, stops the Floci container, and removes the local registry and every image or volume labeled `tech-playground=true`. It never touches real AWS: `cloud` modules end with their own `terraform destroy`.

---

## 4. Target repository structure

```
tech-playground/
├── CLAUDE.md                  # this file
├── README.md                  # setup, tool versions, how to run and clean
├── ROADMAP.md                 # current study plan (Linux only for now)
├── LICENSE                    # MIT (code)
├── LICENSE-docs               # CC BY 4.0 (docs)
├── Makefile                   # the lab interface
├── .gitignore
├── .gitleaks.toml
├── .pre-commit-config.yaml
├── cluster/
│   └── kind-config.yaml       # 1 control-plane + 1 worker, pinned node image, ports 80/443
├── vm/
│   └── Vagrantfile            # VMs for runtime: vm (libvirt/KVM, pinned box)
├── scripts/                   # helpers called by the Makefile
├── categories/
│   └── linux/
│       ├── README.md          # category overview + module index
│       └── filesystem/
│           ├── module.yaml    # metadata
│           ├── README.md      # goal, concepts, challenges, solutions in <details>
│           ├── lab/           # manifests applied by `make start`
│           ├── check.sh       # automated validation
│           └── NOTES.md       # Júlio's personal notes
├── projects/                  # cross-category projects (e.g. a Go app)
├── journal/                   # one entry per study session
├── decisions/                 # ADRs
├── templates/
│   ├── module/                # skeleton used by `make new-module`
│   ├── journal-entry.md
│   └── adr.md
├── .github/workflows/         # CI
└── .claude/
    ├── settings.json          # permissions (deny reading secrets)
    └── commands/              # lab slash commands
```

---

## 5. Module conventions

### IDs and naming

- A module's ID is `category/slug`, for example `linux/filesystem`. **There is no numbering.**
- A module's namespace is the ID with `/` replaced by `-`: lowercase, 63 characters at most.
- Modules link to each other with Markdown links. There is no mandatory order between them.

### `module.yaml`

```yaml
id: linux/filesystem
title: Filesystem and permissions
category: linux
status: todo # todo | doing | done
runtime: kind-pod # kind-pod | kind-node | vm | host | aws-local | cloud
image: ubuntu:24.04 # pinned, never :latest
related: [linux/processes]
estimate: 2h
tags: [fundamentals]
```

`related` is a soft "see also" list, not a prerequisite.

### Module `README.md` template

1. **Goal**, in one sentence
2. **Minimal concepts**, with links to official docs
3. **Challenges**, each with a clear done criterion (what `check.sh` validates)
4. **Break it on purpose**: a troubleshooting scenario
5. **Reflection**: how does this show up in production?
6. **Solutions**, inside collapsed `<details>` blocks

---

## 6. Makefile interface (target)

| Command                               | What it does                                                                                                                   |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `make setup`                          | Installs the pre-commit hooks (gitleaks, linters)                                                                              |
| `make doctor`                         | Checks dependencies, that Docker and libvirt are running, and free RAM                                                         |
| `make up`                             | Creates the 2-node Kind cluster                                                                                                |
| `make start M=linux/filesystem`       | Prepares the module's runtime (pod, node, VM or Floci) and applies `lab/`                                                      |
| `make shell M=linux/filesystem`       | Opens a shell in the module's pod, node or VM; for `aws-local`, a shell with the Floci endpoint and dummy credentials exported |
| `make check M=linux/filesystem`       | Runs the module's `check.sh`                                                                                                   |
| `make reset M=linux/filesystem`       | Recreates the module's namespace, rebuilds its VM, or restarts Floci with empty state                                          |
| `make vm-destroy`                     | Destroys the running VM                                                                                                        |
| `make floci-down`                     | Stops the Floci container                                                                                                      |
| `make new-module C=linux N=processes` | Scaffolds a module from `templates/module/` and validates the slug                                                             |
| `make nuke`                           | Deletes the cluster, destroys any VM, stops Floci, removes everything labeled `tech-playground=true`                           |

In early modules the Makefile hides Kubernetes on purpose. Later Kubernetes modules reveal what each target does. When the Go category matures, a planned project is to rewrite this Makefile as a `lab` CLI in Go.

---

## 7. Quality, security and conventions

### Secret protection: five layers

| Layer                                             | Where it acts     | What it catches                                                                                |
| ------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------- |
| 1. `.gitignore`                                   | Before staging    | `.env*`, `*.pem`, `*.key`, `kubeconfig*`, `*.tfstate*`, `.terraform/`, `.vagrant/`, `secrets/` |
| 2. pre-commit + gitleaks                          | Local commit      | Secrets inside tracked files                                                                   |
| 3. GitHub Action (gitleaks)                       | Every push and PR | Anything that skipped the local hook                                                           |
| 4. GitHub secret scanning + push protection       | GitHub server     | Known token formats                                                                            |
| 5. `.claude/settings.json` deny rules + this file | Claude sessions   | Claude reading or writing secrets                                                              |

### CI (GitHub Actions)

- `gitleaks`: secret scanning
- `shellcheck`: every `check.sh` and script
- `yamllint` plus schema validation of every `module.yaml`
- `lychee`: broken-link check

### Conventions

- **Conventional commits:** `feat(linux): ...`, `docs(journal): ...`, `chore(ci): ...`
- Journal entries and ADRs follow the files in `templates/`.
- **Licensing:** MIT for code, CC BY 4.0 for docs.

---

## 8. Decisions already made

These become ADRs in `decisions/` during bootstrap step 5.2, using the format context, decision, consequences.

| ADR  | Decision                                                                                                                                                                                                                                     |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0001 | Kind is the default runtime, hidden behind `make` in early modules (rejected: k3d; plain Docker first)                                                                                                                                       |
| 0002 | Cluster of 2 nodes: 1 control-plane + 1 worker                                                                                                                                                                                               |
| 0003 | `make` is the lab interface (rejected: `just`)                                                                                                                                                                                               |
| 0004 | Content organized by category, IDs `category/slug`, no numbering; links replace a fixed order                                                                                                                                                |
| 0005 | A single `ROADMAP.md`, starting with Linux only (rejected: multiple learning paths)                                                                                                                                                          |
| 0006 | Go is the programming-language category (rejected: Java)                                                                                                                                                                                     |
| 0007 | Public repo with layered secret protection                                                                                                                                                                                                   |
| 0008 | Everything in English                                                                                                                                                                                                                        |
| 0009 | Tool versions documented in `README.md` and `CLAUDE.md`, with no version manager (rejected: mise/asdf)                                                                                                                                       |
| 0010 | MIT for code, CC BY 4.0 for docs                                                                                                                                                                                                             |
| 0011 | Module runtime declared in `module.yaml`: `kind-pod`, `kind-node`, `vm`, `host`, `cloud`                                                                                                                                                     |
| 0012 | Solutions live in collapsed `<details>` blocks in each module README                                                                                                                                                                         |
| 0013 | VMs via Vagrant + libvirt/KVM as a complementary `vm` runtime, one VM at a time (rejected: containers only; Multipass; Terraform + libvirt for now)                                                                                          |
| 0014 | Fidelity ladder Kind → VMs → Floci → real AWS; Kind stays the default (rejected: VMs for everything, which means slow feedback and cluster upkeep in every module; EKS as the base, which costs money and needs an AWS account to replicate) |
| 0015 | Floci as the AWS emulator, through a new `aws-local` runtime: a Docker container managed by `make`, outside Kind; real AWS (`cloud`) only for what Floci does not reproduce (rejected: LocalStack; real AWS by default)                      |
| 0016 | Gateway API with Traefik for ingress; ports 80/443 mapped in `kind-config.yaml` at creation (rejected: ingress-nginx, retired in March 2026)                                                                                                 |

Still open: what the cross-category Go project in `projects/` will be.

---

## 9. Tool versions

Fill this table in during bootstrap step 0.2 with the output of each tool's version command, and keep it in sync with `README.md`. Pin the Kind node image to the Kubernetes version that matches the installed Kind release.

| Tool                             | Version        | Needed from                                   |
| -------------------------------- | -------------- | --------------------------------------------- |
| Docker                           | 29.10.0        | Step 0                                        |
| kind                             | 0.33.0         | Step 0                                        |
| Kind node image (`kindest/node`) | _TBD_          | Step 3                                        |
| kubectl                          | v1.37.2        | Step 0                                        |
| make                             | 4.4.1          | Step 0                                        |
| git                              | 2.53.0         | Step 0                                        |
| yq                               | v4.49.2        | Step 0 (lets the Makefile read `module.yaml`) |
| gitleaks                         | _TBD_          | Step 2                                        |
| pre-commit                       | _TBD_          | Step 2                                        |
| shellcheck                       | _TBD_          | Step 6                                        |
| yamllint                         | _TBD_          | Step 6                                        |
| Go                               | _TBD_          | First Go module                               |
| Vagrant + vagrant-libvirt        | _TBD_          | `linux/storage`                               |
| libvirt / QEMU-KVM               | _TBD_          | `linux/storage`                               |
| Floci image (`floci/floci`)      | _TBD_ (pinned) | First AWS module                              |
| AWS CLI v2                       | _TBD_          | First AWS module                              |
| Terraform                        | _TBD_          | First IaC module                              |

---

## 10. Bootstrap plan

Building the lab is the first learning module. Claude guides Júlio through these steps **in order, one at a time**.

**At the start of each session:**

1. Find the first unchecked step below.
2. Confirm it against the repository's actual state (files present, `git log`, `kind get clusters`).
3. Continue from there.

**For each step:** explain the goal and the concepts, describe what to create, give hints by level, verify the "done when" criterion, then check the box and commit.

### Step 0: Prepare the host

- [x] 0.1 Install Docker, kind, kubectl, make, git and yq. Concepts: what Kind is (Kubernetes nodes as Docker containers) and why kubectl is separate.
- [x] 0.2 Record every version in section 9.
- **Done when:** all version commands work, and `docker run --rm hello-world` succeeds.

### Step 1: Repository foundation

- [ ] 1.1 Create the public GitHub repo `tech-playground` and clone it.
- [ ] 1.2 Write `.gitignore` **before the first commit** (patterns from section 7).
- [ ] 1.3 Add `LICENSE` (MIT) and `LICENSE-docs` (CC BY 4.0).
- [ ] 1.4 Add a skeleton `README.md`, plus this `CLAUDE.md`.
- [ ] 1.5 Enable secret scanning and push protection in the GitHub repo settings.
- [ ] 1.6 First commit (`chore: initial repository structure`) and push.
- **Done when:** the repo is on GitHub with the protections enabled, and `git status` is clean.

### Step 2: Secret protection

- [ ] 2.1 Install gitleaks and pre-commit; write `.pre-commit-config.yaml` and `.gitleaks.toml`.
- [ ] 2.2 Create `.claude/settings.json` with `permissions.deny` for `.env*`, `*.pem` and `*.key`.
- [ ] 2.3 Prove it works: commit a fake token in a scratch file, watch the hook block it, then delete the file.
- **Done when:** the hook blocks the fake secret, and Claude cannot read `.env.local`.

### Step 3: The cluster

- [ ] 3.1 Write `cluster/kind-config.yaml`: cluster name `tech-playground`, 1 control-plane + 1 worker, pinned node image, and `extraPortMappings` for host ports 80 and 443. Concepts: control plane vs worker, why the image is pinned, and why port mappings must exist at creation time.
- [ ] 3.2 Start the `Makefile` with `up`, `nuke` and `doctor`. Concepts: Make targets, `.PHONY`, variables.
- [ ] 3.3 Run `make up`, `kubectl get nodes`, `docker ps`, then `make nuke`.
- **Done when:** both nodes are `Ready` after `make up`, `docker ps` shows ports 80 and 443 mapped on the control-plane container, and nothing labeled or named `tech-playground` is left after `make nuke`.

### Step 4: Module machinery

- [ ] 4.1 Create `templates/module/` (`module.yaml`, `README.md`, `lab/`, `check.sh`, `NOTES.md`).
- [ ] 4.2 Write helper scripts in `scripts/` that read `module.yaml` with yq.
- [ ] 4.3 Add `start`, `shell`, `check` and `reset` to the Makefile, supporting the `kind-pod` and `kind-node` runtimes. `vm` support is added later, in `linux/storage`.
- [ ] 4.4 On `start`, create the namespace with the label, a ResourceQuota and a LimitRange. Concepts: namespaces, quotas, labels.
- [ ] 4.5 Add `new-module` with slug validation.
- **Done when:** `make new-module C=linux N=filesystem` produces a valid skeleton.

### Step 5: Documentation machinery

- [ ] 5.1 Write `templates/journal-entry.md` and `templates/adr.md`.
- [ ] 5.2 Record ADRs 0001–0016 from section 8 in `decisions/`.
- [ ] 5.3 Write `ROADMAP.md` with the Linux modules (section 11), `categories/linux/README.md`, and the first journal entry.
- **Done when:** every decision in section 8 has an ADR file, and the roadmap links to every planned Linux module.

### Step 6: CI

- [ ] 6.1 Add a GitHub Actions workflow running gitleaks, shellcheck, yamllint, `module.yaml` schema validation and lychee.
- [ ] 6.2 Open a test PR and see every check pass.
- **Done when:** CI is green on `main`.

### Step 7: Claude slash commands

- [ ] 7.1 Create `.claude/commands/`: `start-module.md`, `hint.md`, `break-it.md`, `wrap-up.md` (section 12).
- [ ] 7.2 Try each command once.
- **Done when:** `/wrap-up` writes a correct journal entry.

### Step 8: First module, end to end

- [ ] 8.1 Write `categories/linux/filesystem/` following the module template.
- [ ] 8.2 Run the full lifecycle: `make up` → `start` → `shell` → `check` → `reset` → `nuke`.
- [ ] 8.3 Mark the bootstrap complete in the journal.
- **Done when:** a fresh clone, followed by `make doctor`, `make up` and `make start M=linux/filesystem`, works with no manual steps.

After step 8, normal module study begins and sections 2 and 3 govern every session.

---

## 11. Initial roadmap (Linux)

The order below is a suggestion, not a requirement.

| Module                  | Runtime   | Focus                                                            |
| ----------------------- | --------- | ---------------------------------------------------------------- |
| `linux/filesystem`      | kind-pod  | Directory tree, navigation, links, mounts overview               |
| `linux/permissions`     | kind-pod  | Users, groups, chmod/chown, sudo                                 |
| `linux/processes`       | kind-pod  | ps, top, signals, jobs, `/proc`                                  |
| `linux/text-processing` | kind-pod  | grep, sed, awk, pipes, redirection                               |
| `linux/shell-scripting` | kind-pod  | Bash scripts, variables, conditionals, exit codes                |
| `linux/packages`        | kind-pod  | apt, repositories, installing and removing software              |
| `linux/systemd`         | kind-node | Units, services, timers, `systemctl`                             |
| `linux/logs`            | kind-node | journald, `/var/log`, log rotation                               |
| `linux/storage`         | vm        | Disks, partitions, mkfs, LVM, `fstab`, swap (introduces Vagrant) |
| `linux/boot`            | vm        | Boot sequence, GRUB, initramfs, systemd targets, rescue mode     |
| `linux/kernel`          | vm        | Kernel modules, `sysctl`, `dmesg`, kernel updates                |

---

## 12. Slash commands (to build in step 7)

| Command              | Behavior                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `/start-module <id>` | Reads the module, runs or explains `make start`, sets `status: doing`, states the session goal                      |
| `/hint`              | Gives the next hint level for the current challenge; never skips a level                                            |
| `/break-it`          | Introduces a realistic fault in the module's environment and asks Júlio to diagnose it, without revealing the cause |
| `/wrap-up`           | Writes the journal entry, updates the module status, proposes ADRs, suggests a commit message                       |

Later Claude features to explore here: hooks (run `check.sh` automatically) and subagents (a reviewer that audits the documentation).
