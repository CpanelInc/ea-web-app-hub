# Web Apps

## This Document

This document is not a design doc in the traditional sense. It’s more like the base principles and requirements to base implementation on. In other words, if all of these things are met we have succeeded.

As such, it is intentionally light on implementation detail.

## The Feature

This feature is intended to improve the experience of deploying web apps from any source but especially AI-generated apps and AI-based deployment.

## Background

This document is distilled from https://webpros.atlassian.net/wiki/spaces/ZC/pages/6692208704/AI+friendly+Web+Apps+Technical

… which is distilled from the TI’s epic’s descriptions and various discussions

… which is distilled from https://webpros.atlassian.net/wiki/spaces/PROD/pages/6644629597 and https://webpros.atlassian.net/browse/TI-205

There is also this phase 1 prioritization document: https://webpros.atlassian.net/wiki/spaces/PROD/pages/6688145414/Phase+1+Feature+Prioritization+Launch+Blockers+vs+Fast+Follow

## App Types

Most AI apps are Node.js-based, so we are starting with NodeJS support.

We should be able to support any language/framework. All languages/frameworks are supported via [Adapters](#adapters) and should require no changes to the [API](#api). e.g. If an [API](#api) change is required to add support for a new thing we have failed.

## API

This should cover all necessary tasks in web app lifecycle and management.

The API MUST have no [App Type](#app-types) specific knowledge and MUST do no [App Type](#app-types) specific logic.

Instead it will consume [App Type adapters](#adapters) and then, based on the adapter/limits/input/etc, call [`ea-podman`](#ea-podman) appropriately.

For example, a “get available” call would return a subset of [Adapter](#adapters) data filtered through the applicable [limits](#limits): first the server settings for which [App Types](#app-types) are enabled at all (e.g. Node.js yes, Python no, PSGI yes), then the user’s usage on top of that (e.g. Node.js 0, PSGI 2). It would also include the user’s current calculated limits and usage — e.g. for Node.js: the user has 1, is limited to 2, and the current Node.js resource limits are ….

## MCP

The [API](#api) is the contract; any MCP or [UI](#ui) is a client of it. WebPros Dashboard MCP (any MCP really) will consume the [API](#api)’s openapi spec files to be able to operate on a user’s web apps.

**The MCP server itself, and the auth/token system that lets it talk to the cPanel API, are out of scope here.** That auth layer is being built separately by 3 dedicated TIs and is a hard prerequisite for any MCP↔cPanel interaction. Our responsibility ends at the [API](#api) contract.

## UI

UIs, just like MCPs, will consume the [API](#api). First implementing in `meridian` then later `jupiter`.

## Mixpanel

* Our [UIs](#ui) will do mixpanel
* Our [MCP](#mcp) will do mixpanel
* Our [API](#api) will not do mixpanel
  * doing so would result in duplicates
  * results would be inaccurate when caller fails to pass correct info
* We don’t/can’t track 3rdparty usage in mixpanel

## Limits

Requirements in this section are written in [EARS](https://alistairmavin.com/ears/) (Easy Approach to Requirements Syntax). Each has a stable ID (e.g. `LIM-RES-4`) so code, tests, and Jira cases can cite it. In them, **the system** means Web Apps: the [API](#api) and the [UI](#ui)/[MCP](#mcp) clients acting through it. The templates used are:

* Ubiquitous: _The system shall …_
* Event-driven: _When \<trigger\>, the system shall …_
* State-driven: _While \<state\>, the system shall …_
* Optional feature: _Where \<feature is present\>, the system shall …_
* Unwanted behavior: _If \<condition\>, then the system shall …_

Prose that is not a requirement (rationale, background, the podman flag table) is kept as written and does not carry an ID.

These requirements describe planned work or a decision outside this repository, and are written as the plan:

* **Dropping `--cgroups=enabled` (CPANEL-58198).** The `containers.conf` pin (LIM-ENF-1, LIM-ENF-33) is in ea-podman's 2.0 branch (EA4-369 T1.2, ea-podman `9f21ac3`), and that branch never passes the flag: a unit test there fails if anything in `SOURCES/` passes `--cgroups`, `--cgroup-parent` or `--cgroup-conf`. The flag is still passed on the unmerged `CPANEL-57513` and `CPANEL-57893` branches when a cap is injected, and has to go when they are rebased onto 2.0; that test will refuse it.
* **Create-time filter after EA4-352 (CPANEL-58254).** The filter is merged (PR #48). After EA4-352 there is no `user@<uid>.service` manager, so only the slice branch of LIM-ENF-33 applies; with no slice yet, both reads fail and the caps pass through. The `user@` branch is the pre-EA4-352 path and was never run live against ea-podman code (the user manager does not run on CloudLinux 8.10 or 9.8 under v2).
* **Root-side units core (EA4-369).** ea-podman's branch `EA4-369` (pull request #55 into `EA4-352-ea-podman`) has the units module these requirements call into, measured on nine hosts (systemd 239 to 257, podman 3.4 to 5.8, cgroup v1 and v2). What it pins down here:
  * **LIM-ENF-33, regenerating the pin:** `ensure_pinned_config()` re-renders `containers.conf` when its marker does not match the host, from the package scriptlets, from the anchor unit's root helper (so at the first container start after a cgroup switch) and from `ensure_runtime` (T1.3 `6037743`, T1.6 `0ed1dae`).
  * **LIM-ENF-19, LIM-ENF-3, LIM-ENF-21:** `units::set_slice_properties($user, %props)` takes `MemoryLow`, `MemoryMax`, `CPUQuota` and `TasksMax` only; memory as bytes, with K, M, G or T, or as a percentage of RAM; `CPUQuota` as a percentage; `TasksMax` as a count or `infinity`, never a percentage (systemd 249 to 257 write a tenth of one). `MemoryMax` below 1M is refused. The floor in force on the slice is the larger of what is set and the sum of the account's units' `MemoryLow` (LIM-ENF-22), and `eapodman.slice` carries the sum over the accounts, never more than the host's RAM. `units::clear_slice_properties($user)` takes the settings off a running slice at once; on systemd 257 removing the drop-ins and reloading is not enough for that, so it sets explicit defaults first.
  * **LIM-ENF-20:** `units::release_runtime($user)` removes the drop-ins and what was asked for, and for the deleted-user path takes the uid the account had (`uid => N`, recorded in the registry entry). If an account is removed without it, a new account that gets the uid does not have the old settings applied: the remembered request names its owner.
  * **LIM-ENF-28:** `ensure_runtime` gives `eapodman.slice` and each account slice their `TasksMax` from `runtime.conf` (33% of the smaller of `threads-max` and `pid_max`, as a count), and names in a warning any limit the host has on `user-.slice` or `user-<uid>.slice`, which no longer reaches containers.
  * **Health checks:** podman's own scheduling needs a user manager, so a root timer per container runs them: the first when the container starts, then at the container's interval, never below `health_min_interval` (30s by default); `--health-interval disable` schedules none (T1.5a `6358282`). A check that `podman update` changes takes effect at the next `HEALTH_SYNC` (EA4-370).
  * **After a cgroup switch:** the registry records the cgroup version each container was created under, and root's ea-podman commands name the containers created under the other one with `ea-podman upgrade --force <name>`: created on v1 they run without their limits, created on v2 they cannot start on v1 (T1.7 `c162ece`).
* **Cap-store lifecycle (LIM-ENF-30, 34 to 36).** EA4-369 to 372 do not deliver it. The root-side removal that clears a record as the last step of an uninstall, and the root-side lock on the store, are ea-podman work under CPANEL-57513. The plugin’s adminbin (CPANEL-58035) calls that removal for the caller’s own container and drops its account-callable clear. LIM-ENF-35 is not enforced by ea-podman: the plugin charges the lowered figure early, and the gap until the recreate is a documented limit.
* **Failed first deploy (LIM-RES-14).** The plugin keeps the charge, so root may refuse a change the plugin allowed.

The section is organized as: the requirements (below, through [Standalone limits](#standalone-limits)), then [Observed behavior](#observed-behavior), [Acceptance criteria](#acceptance-criteria), [Examples](#examples), [Constraints](#constraints) and [Out of scope](#out-of-scope).

* **LIM-1** The system shall not allow a user to change their resource totals, their app count maximum, or anything that sets them.
* **LIM-2** The system shall let a user choose, within their total, how much each of their apps gets.
* **LIM-3** The system shall not apply limits per [App Type](#app-types); the system shall base limits only on the resources and ports an app uses.

> **Note — these limits govern what our system does on a user’s behalf.** They’re the values the [API](#api)/[UI](#ui)/[MCP](#mcp) apply when deploying and managing an app through Web Apps. A user with normal shell access still has ordinary container operability outside of that — they can run an arbitrary image or container directly, just as they can today, and those aren’t bound by Web Apps’ limits. That’s expected container behavior, not a gap in this design; we’re noting it so the scope of the limits is clear. (And it may not even arise for WebPros Dashboard users if they can’t log into their cPanel account as a normal user.)

### Resource limits

The resources are **CPU** and **Memory**.

Memory amounts are in MiB (1,048,576 bytes), the unit podman’s `m` suffix and the plugin’s `memory_mb` values use.

* **LIM-RES-1** The system shall support limits on two resources: CPU and Memory.
* **LIM-RES-2** Where a resource has both a hard and a soft limit, the system shall support both and track each on its own.
* **LIM-RES-3** The system shall count hard allocations against the hard total and soft memory allocations against the soft memory total. CPU weights, the soft CPU limit, are not counted (LIM-RES-37).

**Total per user.** Each level defaults to the one above it. A more specific level overrides a broader one and may set any value, higher or lower.

1. **Default** — the built-in total per user, shipped with Web Apps.
1. **Global** — this server’s total per user.
1. **User** — this user’s total, set on their WHM account package.

* **LIM-RES-4** The system shall resolve a user’s effective total for each resource limit in the precedence User, then Global, then Default, using the first level that has a value.
* **LIM-RES-5** Where a more specific level sets a total, the system shall use it whether it is higher or lower than the broader level’s.

**Allocation per app.** Every app _instance_ has its own CPU and Memory setting, which the user chooses from their remaining total. It also has a CPU weight, which the user chooses from five fixed values and which is not drawn from a total (LIM-RES-19, LIM-RES-37).

* **LIM-RES-6** The system shall give every app instance its own CPU setting, its own CPU weight, and its own Memory setting, where the Memory setting is a hard limit and a soft limit.
* **LIM-RES-7** The system shall not create an app instance without a CPU setting, a CPU weight and a Memory setting.
* **LIM-RES-8** The system shall not provide a fallback for an app instance that has no setting; such an app is a defect, not a state to handle.
* **LIM-RES-9** The system shall calculate usage as the sum of the configured per-app settings that have a total (LIM-RES-37), and shall not use measured consumption.
* **LIM-RES-10** When a deploy is requested, if the app’s setting does not fit within the remaining total (total minus usage), then the system shall refuse the deploy.
* **LIM-RES-11** When a change to an app’s setting is requested, if the new value does not fit within the remaining total, counting that app’s current allocation as available, then the system shall refuse the change.
* **LIM-RES-12** When a deploy is requested, the system shall count the app’s allocation toward usage immediately, so that queued or concurrent deploys cannot together exceed the total.
* **LIM-RES-34** The system shall check and reserve a user’s allocation (LIM-RES-10, LIM-RES-12) and app slot (LIM-CNT-2) as one critical section under that user’s registry lock, held from the check until the reservation is saved.
* **LIM-RES-13** When an app is deleted, the system shall release its allocation.
* **LIM-RES-14** When a deploy fails or is cancelled, the system shall release the allocation reserved for it when it was requested, except that a first deploy that fails after its container was created shall keep its cap-store charge until the app is retried or deleted, because dropping the record would let the account recreate the app uncapped (LIM-ENF-36); as a result, root may refuse a change the plugin allowed.
* **LIM-RES-15** When a total is lowered below current usage, the system shall not stop running apps, and shall flag the overage (see LIM-RES-22 and LIM-RES-23).
* **LIM-RES-16** While usage exceeds a total, the system shall refuse new deploys.
* **LIM-RES-17** If a limit value is not positive, then the system shall reject it. If a hard memory limit is below 6 MiB or a CPU limit is below 0.01, then the system shall reject it too, because the cap store setter refuses those values (LIM-ENF-31) and the failure would otherwise come late, after the build.
* **LIM-RES-18** If an app’s soft memory limit exceeds its hard memory limit, or a user’s soft memory total exceeds their hard memory total, then the system shall reject it.
* **LIM-RES-19** The system shall support a soft CPU limit as a CPU weight, which the [API](#api) accepts as one of five named values: `very_low`, `low`, `normal`, `high` and `very_high`. CPU therefore has a hard limit and a weight, and Memory has a hard limit and a soft limit. A user may also set any other `--cpu-shares` value in their own `ea-podman.json` (LIM-RES-41).

**Lock hold time.** The registry lock is per user, so it only makes one user’s own requests wait for each other. Today `stage()` holds it across a git clone or archive extraction bounded at 300 seconds, so a second request from the same user can wait that long. This is accepted. The new checks are cheap reads of the registry, and LIM-RES-34 must not add network or build work inside the lock.

**CPU weight.** A CPU weight is a priority among a user’s own apps, not an amount of CPU. Each weight maps to a fixed `--cpu-shares` value, and each step doubles the one below it:

| `cpu_weight` | `--cpu-shares` | Relative to `normal` |
|---|---|---|
| `very_low` | 256 | 1/4 |
| `low` | 512 | 1/2 |
| `normal` | 1024 | 1 |
| `high` | 2048 | 2 |
| `very_high` | 4096 | 4 |

* **LIM-RES-35** The system shall map each CPU weight to the `--cpu-shares` value in the table above, and shall not accept any other share value through the [API](#api).
* **LIM-RES-36** When a deploy request gives no CPU weight, the system shall use `normal`. The weight lives only as the `--cpu-shares` value in the container’s recorded start arguments (`ea-podman.json`), and the system shall not store it anywhere else.
* **LIM-RES-37** The system shall not count CPU weights toward usage or against a total, and shall not give them a total, a cascade level or an overage.
* **LIM-RES-38** If a CPU weight in an [API](#api) request is not one of the five values, including `custom`, then the system shall reject it.
* **LIM-RES-40** The system shall read an app’s CPU weight from the `--cpu-shares` value in its container’s recorded start arguments. When the value is one of those in the table above, the [API](#api) shall report its name. For any other value, the [API](#api) shall report `cpu_weight` of `custom` and the raw number as `cpu_shares`, and shall not accept `custom` as input.
* **LIM-RES-41** Where a user has set their own `--cpu-shares` value in an app’s `ea-podman.json`, the system shall pass it unchanged and shall not rewrite it on a redeploy, a restart or any other change, except a change of CPU weight through the [API](#api) (LIM-ENF-16). A weight only ranks that user’s own apps (LIM-RES-37), so the system shall not restrict the value; choosing one that podman accepts is the user’s responsibility.

**Build containers.** An app is built in a separate, temporary container that needs far more than the app does while running.

* **LIM-RES-20** The system shall not count the resources of a build container toward a user’s usage. Builds run in the account’s slice (LIM-ENF-18), so their memory does count against the slice’s `MemoryMax` (LIM-ENF-21) and a build can be killed by it. This is accepted behavior.
* **LIM-RES-21** The system shall limit each build container to a fixed cap that the user cannot change. The system shall not give a build container `--memory-swap`: a build is short and is the preferred victim of a slice OOM (LIM-ENF-26), and the slice does not cap swap (LIM-ENF-2), so a build’s overflow can go to host swap, which is accepted.
* **LIM-RES-32** The system shall run at most one build container per user at a time, so that the memory a user’s builds can use is bounded by one build cap, not by the number of apps.
* **LIM-RES-33** If a user requests a deploy while one of their build containers is running, then the system shall refuse the deploy, before reserving any allocation or app slot, and return the error category `build_in_progress`.
* **LIM-RES-39** The system shall run each build container at the `low` CPU weight, fixed and not changeable by the user, so that a build contests the user’s running apps for CPU at half the weight of a `normal` app.

**Overage.** An overage is usage above a total, for example after the total is lowered (LIM-RES-15).

* **LIM-RES-22** The system shall derive an overage from the current totals and usage each time it is needed, and shall not store it.
* **LIM-RES-23** The [API](#api) shall report, for each resource, the amount by which usage exceeds the total, in the same call that reports limits and usage.
* **LIM-RES-24** If a deploy or a change is refused because of a limit, then the [API](#api) shall return the error category `limit_exceeded` and a separate `error_limit` value that names which limit was hit (see LIM-RES-30).

**Existing apps.** Apps deployed before per-app allocations existed have no setting, which LIM-RES-7 and LIM-RES-8 do not allow.

* **LIM-RES-25** When Web Apps is upgraded to a version with per-app allocations, the system shall once, during the upgrade and not on first read, set the Memory of each existing app instance to the amount it has at that time and its soft memory to half that amount, rounded down to a whole MiB, matching the ratio of the Default totals (LIM-RES-27), and shall write them to the cap store (LIM-ENF-30). ea-podman does not import the old flags and does not remove them from `ea-podman.json`, so the plugin’s backfill (CPANEL-58035) shall write the caps to the store and then run `upgrade --force` to apply them (under `--force` ea-podman recreates every container on every host, including a host that cannot enforce them, and also starts a container that was stopped, which the backfill accepts and does not undo); without that write an app would run with no per-container cap at its next recreate.
* **LIM-RES-26** When the upgrade in LIM-RES-25 runs, the system shall set the CPU of each existing app instance to the default for its [Adapter](#adapters), because CPU has not been limited until then and a limit must be positive (LIM-RES-17), and shall record `--cpu-shares=1024` (`normal`) in the start arguments of its container, which takes effect at the recreate that `upgrade --force` performs during the upgrade (LIM-RES-25, LIM-RES-36), and shall write the hard CPU cap to the cap store (LIM-ENF-30), whether or not the host can enforce it now.
* **LIM-RES-27** The built-in Default totals shall be 2048 MiB of hard memory, 1024 MiB of soft memory and 4.0 CPU, enough for the default maximum of 4 apps at 512 MiB hard, 256 MiB soft and 1.0 CPU each. The Default soft memory total is always set, so the cascade in LIM-RES-4 always ends in a value for every resource. An adapter that sets no default CPU of its own shall default to 1.0 CPU.
* **LIM-RES-28** If the upgrade in LIM-RES-25 leaves a user in overage, for example a package that allows 10 apps against the 2048 MiB Default, then the system shall leave their apps running and refuse new deploys under LIM-RES-16 until their usage is within the total; this is intended, not a defect.
* **LIM-RES-29** When the upgrade in LIM-RES-25 finishes, the system shall log how many users it left in overage.

**Error identifiers.** A failed call carries one `error_category` value. Every refusal for a limit uses the category `limit_exceeded`, and a second metadata field, `error_limit`, names the limit. Three other failures are their own categories.

| `error_category` | `error_limit` | Returned when |
|---|---|---|
| `limit_exceeded` | `memory_hard` | a deploy or change does not fit the hard memory total |
| `limit_exceeded` | `memory_soft` | a deploy or change does not fit the soft memory total |
| `limit_exceeded` | `cpu_hard` | a deploy or change does not fit the CPU total |
| `limit_exceeded` | `app_count` | the user is not under their maximum app count |
| `port_pool_exhausted` | none | the server’s port pool is exhausted |
| `build_in_progress` | none | the user already has a build container running |
| `webapps_unavailable_limits_not_enforced` | none | limits cannot be enforced for either resource and the administrator has not acknowledged |

* **LIM-RES-30** The [API](#api) shall use the `error_category` and `error_limit` values in the table above, and shall not rename them once released.
* **LIM-RES-31** The system shall keep returning `limit_exceeded` as the `error_category` for an app count refusal, as it does today, so clients that match on it keep working, and shall add `error_limit` without changing that category.

#### Account slice

Containers are root-owned system units that run as the account (`User=`), not services of a per-user systemd manager. Without a grouping, each would sit in the shared `system.slice` and nothing would tie an account’s containers together. Each account therefore gets one slice, `eapodman-<uid>.slice`, nested under a packaged parent, `eapodman.slice` (LIM-ENF-28). A top-level slice per account was rejected: each would sit beside `system.slice` with the same weight, which breaks CPU fairness. Either layout stops `user-<uid>.slice` limits covering containers, so each account slice gets a default `TasksMax` (LIM-ENF-28), and admin limits that were on `user-<uid>.slice` must be set on `eapodman-<uid>.slice` instead (EA4-352). A nested slice’s `memory.low` is capped by the protection of its parents, which is why the parent’s floor is kept at the sum of the account floors.

#### Podman flags

| Limit | Podman flag | cgroup v2 | cgroup v1 |
|---|---|---|---|
| Hard memory | `--memory` | `memory.max` — ceiling; OOM-kill above it | `memory.limit_in_bytes` — ceiling; OOM-kill above it |
| Hard memory (swap) | `--memory-swap`, set equal to `--memory` | `memory.swap.max` | `memory.memsw.limit_in_bytes` — needs kernel swap accounting |
| Soft memory | `--memory-reservation` | `memory.low`, floor, best effort (see Soft memory) | `memory.soft_limit_in_bytes`, reclaim target under memory pressure |
| Hard CPU | `--cpus` (shorthand for `--cpu-period` + `--cpu-quota`) | `cpu.max` — ceiling on CPU time | `cpu.cfs_quota_us` / `cpu.cfs_period_us` — ceiling on CPU time |
| Soft CPU (CPU weight) | `--cpu-shares` | `cpu.weight` - relative priority, converted from shares | `cpu.shares` - relative priority, default 1024 |

* **LIM-ENF-1** When the system starts an app container, it shall apply the app’s limits for each resource whose limits can be enforced (LIM-ENF-4), using the podman flags in the table above, and, where the host is on cgroup v2, shall create the container in split cgroup mode, which the pinned `cgroups = "split"` in `containers.conf` sets (LIM-ENF-4a). Without split podman records the limits but does not apply them (see [Observed behavior](#observed-behavior)). EA4-352 pins `cgroups = "split"` and refuses start arguments that override it. On cgroup v1 the same flag stops a rootless container starting (see Observed behavior), so the system shall not set `cgroups = "split"` where limits cannot be enforced because the host is on cgroup v1 (LIM-ENF-4a). Once the EA4-352 pin lands, ea-podman shall pass no `--cgroups` flag, so the pin in the root-owned `CONTAINERS_CONF` applies and an account’s `containers.conf` is ignored (CPANEL-58198). Removing the flag and pinning `CONTAINERS_CONF` ship in the same release (EA4-369 T1.2), and start arguments that set `--cgroups*` are refused (LIM-ENF-5). A command-line `--cgroups` beats the `containers.conf` pin, and under system units with `--cgroup-manager=cgroupfs` on cgroup v2 `enabled` with caps was not enforced (AlmaLinux 10.2, and the unpinned run on CloudLinux 9.8: the container stayed in the unit’s cgroup with `memory.max` at `max`) and failed to start on CloudLinux 8.10 (see Observed behavior).
* **LIM-ENF-2** When the system applies a hard memory limit, it shall set `--memory-swap` equal to `--memory` where swap can be limited, meaning the account’s slice, `eapodman-<uid>.slice` (before EA4-352, its `user@<uid>.service` cgroup), has a `memory.swap.max` file (it exists before the container does, so the check can run at deploy time, and the payload cgroup under it gets the same file). The system shall write `memory_swap` equal to `memory` to the cap store (LIM-ENF-30) whether or not swap can be limited, and where swap cannot be limited ea-podman shall not inject it (LIM-ENF-33) and the system shall note that swap is not capped, because podman refuses to start a container that is given `--memory-swap` without swap accounting. Swap is limited per container only: the slice’s property whitelist has no `MemorySwapMax` (LIM-ENF-19), so a build or an `ea-podman cmd` process is not swap-capped.
* **LIM-ENF-3** Where soft memory limits can be enforced (LIM-ENF-4), the system shall set `MemoryLow` on the account’s slice, `eapodman-<uid>.slice` (LIM-ENF-18), through root-side slice property calls (LIM-ENF-19), matching the user’s soft memory total. The floor used to be set on `user-<uid>.slice`; it moves to the account’s slice. The effective floor on the slice is the larger of that total and the sum of its container units’ `MemoryLow` (LIM-ENF-22), which ea-podman keeps when it writes a unit (EA4-352 F13), so lowering the total below what its units reserve does not lower the floor under them.
* **LIM-ENF-4** Where the host uses cgroup v2, the system shall treat a resource’s limits as enforceable when the controller for it is enabled on the account’s slice (`eapodman-<uid>.slice`), which systemd does on cgroup v2 for the units inside it, or, before EA4-352 when that slice does not exist, on the account’s `user@<uid>.service` cgroup, which the containers run under then (LIM-ENF-33): the memory controller for Memory limits, the cpu controller for CPU limits (the hard limit and the weight). Soft memory limits need no further host setting: the floor is set at every level (LIM-ENF-3, LIM-ENF-22, LIM-ENF-28), so it does not rely on `memory_recursiveprot`. The system shall enforce limits that are enforceable and report each of hard memory, soft memory and CPU as enforced or not.
* **LIM-ENF-4a** If the account’s slice can be read and a limit cannot be enforced there, then the system shall not pass its flags, because on cgroup v2 a cap for a controller that is not available stops the container starting (see Observed behavior): `--memory` and `--memory-swap` for hard memory, `--memory-reservation` and `MemoryLow` for soft memory, and `--cpus` for CPU. The system shall do this by having ea-podman inject only the caps the host can enforce when it creates the container (LIM-ENF-33). Where no cgroup can be read (cgroup v1, or nothing realised yet, such as a first install before the unit has started), ea-podman passes every stored cap through with the cgroup v1 warning, as LIM-ENF-33 decides, because on cgroup v1 podman ignores the flags with a warning on every start and dropping every cap when nothing can be read would uncap a first install on a host that enforces. Where the host is on cgroup v1, the system shall not set `cgroups = "split"` in the pinned `containers.conf`, because split stops a rootless container starting there. The pin is set when the host moves to cgroup v2 and removed when it moves back to cgroup v1, by regenerating the config (LIM-ENF-33). The CPU weight, `--cpu-shares`, is not in the cap store: it stays in the recorded start arguments either way (LIM-RES-36), and where the cpu controller is not enabled podman ignores it with a warning on cgroup v1, while on cgroup v2 it stops the container starting, so ea-podman strips it when it creates the container (LIM-ENF-33). A `--cpu-shares` value the user set in their own `ea-podman.json` is theirs and stays the same way (LIM-RES-41).
* **LIM-ENF-5** If a config the account controls contains any of the flags below, then ea-podman shall reject it (this is ea-podman’s work, tracked in CPANEL-57893, not the Web Apps plugin’s), because they bypass the caps or set limits the admin didn’t. The caps themselves live in a root-owned store (LIM-ENF-30). `--cpu-shares` and `-c` are deliberately not in this list (LIM-RES-41):
  * `--memory` and `-m` (also inside bundled short flags such as `-Pm512m`), `--memory-swap`, `--memory-reservation`
  * `--cpus`, `--cpu-period`, `--cpu-quota`
  * `--cgroup-parent`, `--cgroup-conf`, `--cgroup-manager`, `--cgroups` (any value, including `disabled`)
  * `--pids-limit`, `--oom-kill-disable`, `--runtime`, `--runtime-flag`, `--conmon`, `--hooks-dir`

  This is the ea-podman denylist as of ea-podman PR #44, and ea-podman owns the full set. A new install or write that contains one of these flags is rejected by ea-podman’s start-argument validation. A config that already holds one is handled under LIM-ENF-30. `--cpuset-cpus` and `--memory-swappiness` are allowed on purpose: they narrow or tune and cannot raise a limit.
* **LIM-ENF-6** If a resource’s limits cannot be enforced on the host (see LIM-ENF-4), then the system shall still apply all totals, allocation checks, and app count checks, and shall report that resource as not enforced.
* **LIM-ENF-7** If a limit cannot be enforced on the host, then the system shall warn the administrator in WHM, naming that limit (hard memory, soft memory or CPU), that it is not enforced, that a running app can use more than its allocation, and what is required for enforcement: cgroup v2 with the controller for it enabled on the account’s slice. Where ea-podman reports that the host is on cgroup v1, the warning shall include the instructions ea-podman gives for moving to cgroup v2 (EA4-360).
* **LIM-ENF-8** While neither Memory limits nor CPU limits can be enforced on the host and an administrator has not explicitly acknowledged that, the system shall treat Web Apps as unavailable on the server. While at least one of them can be enforced, the system shall treat Web Apps as available and shall still warn under LIM-ENF-7.
* **LIM-ENF-9** The [API](#api) shall report, for each of hard memory, soft memory and CPU, in a machine-readable field, whether that limit is enforced, so that [UIs](#ui) and [MCPs](#mcp) can tell their users.
* **LIM-ENF-10** The warning in LIM-ENF-7 shall link to a public-facing documentation page that describes the limitations of cgroup v1 hosts and the ways to move to cgroup v2, and that on CloudLinux the account’s LVE limits do not apply to Web Apps processes (LIM-ENF-37).
* **LIM-ENF-11** The system shall store the administrator’s acknowledgement in LIM-ENF-8 as a WHM Tweak Setting, in the shared `Plugins` Tweak Settings module (`Whostmgr::TweakSettings::Plugins`, stored in `/var/cpanel/plugins/plugins.config`).
* **LIM-ENF-12** The Web Apps plugin shall require the `cpanel-plugin-common` package at a version that defines the acknowledgement setting in LIM-ENF-11.
* **LIM-ENF-13** The acknowledgement in LIM-ENF-8 shall apply to the whole server, and the system shall read it each time it checks whether Web Apps is available, not cache it from install time.
* **LIM-ENF-14** While limits can be enforced for at least one resource (LIM-ENF-4), the system shall ignore the acknowledgement; if enforcement is later lost for both, the stored acknowledgement shall apply again without a new prompt.
* **LIM-ENF-15** While Web Apps is unavailable under LIM-ENF-8, the system shall refuse Web Apps API calls and [UIs](#ui) and [MCPs](#mcp) shall hide the feature, and the system shall not stop apps that are already running.
* **LIM-ENF-16** When a change to a deployed app’s CPU weight through the [API](#api) is accepted, the system shall remove every `--cpu-shares` and `-c` entry from the container’s recorded start arguments, including one the user added, write a single `--cpu-shares` entry with the new value, so that a recreate keeps it, and shall apply it to the running container with `podman update --cpu-shares` where CPU limits can be enforced (LIM-ENF-4). If the live update fails, the weight takes effect at the next recreate, and the system shall report that it has not yet taken effect.
* **LIM-ENF-17** When a change to a deployed app’s hard memory, soft memory or hard CPU is accepted (LIM-RES-11), the system shall record it in the root-owned cap store (LIM-ENF-30) and shall apply it when the container is next recreated, and shall not apply it to the running container. Where that resource is enforceable, the system shall report that the change has not yet taken effect (LIM-ENF-33). A plain stop and start of the same container does not count as a recreate. This rule is for per-container flags. A change to the hard memory total applies to the slice’s `MemoryMax` at once (LIM-ENF-21) and this rule does not apply to it.
* **LIM-ENF-18** ea-podman shall run an account’s container units, its anchor unit and the plugin’s build containers in the account’s slice, `eapodman-<uid>.slice`, which is nested under the packaged `eapodman.slice`, and shall run every other process root starts as the account in that slice through one slice runner, except an `ea-podman bash` caller, which root places in the container’s unit (LIM-ENF-24), so that, on a kernel with the `userns_create` hook and `bpf` in the active LSM list, a host rule can allow namespace creation only under `eapodman.slice` (EA4-352 F11; P0-12 found the hook on EL10, CL10 and Ubuntu 24.04 only, not on EL8, CL8, EL9, CL9 or Ubuntu 22.04, and Ubuntu 24.04 needs `bpf` added to the boot `lsm=` list, checked on one host). P0-12’s test rule denied only uid 1000 and above, so root and system accounts below 1000 were allowed everywhere; the uid floor of a shipped rule is an open choice (EA4-352 F11). On CloudLinux these processes stay outside the account’s LVE (LIM-ENF-37).
* **LIM-ENF-19** The system shall set slice properties (`MemoryLow`, `MemoryMax`, `CPUQuota`, `TasksMax`) only as root, by calling `units::set_slice_properties` directly from root callers (WHM and the plugin’s adminbin). The system shall not expose slice properties as an admin action, because the caller of an admin action is always the account. Web Apps itself does not set `CPUQuota` (LIM-ENF-21); it is on the plan’s whitelist only. The function shall accept only those four properties with validated values and shall derive the slice name from `getpwnam`. When the plugin’s adminbin calls it, the adminbin shall derive the account from the session and compute the value itself from the account’s totals and usage (LIM-ENF-21, LIM-ENF-29), and shall take no account name, slice, property or value from the caller, so that an account cannot raise its own slice limit.
* **LIM-ENF-20** When an account is removed, including through the deleted-user path, ea-podman shall remove the slice’s persisted properties in `/etc/systemd/system.control/eapodman-<uid>.slice.d/`, so that a reused uid cannot inherit the old account’s limits. ea-podman also clears the account’s records from the cap store (LIM-ENF-30, keyed by container name) on account removal and on a rename of an account with no containers (counted in podman storage and units, not the registry, because an account can deregister a container without uninstalling it, LIM-ENF-34), so that a new account of the same name does not inherit old caps; the plugin does not have to. A rename of an account that has containers is refused.
* **LIM-ENF-21** Where hard memory limits can be enforced (LIM-ENF-4), the system shall set `MemoryMax` on the account’s slice, `eapodman-<uid>.slice`, to the user’s hard memory total, subject to LIM-ENF-29, through root-side slice property calls (LIM-ENF-19), and shall update it when the total changes. The system shall not set `CPUQuota` for the hard CPU total, because CPU is shared by weight (LIM-RES-37).
* **LIM-ENF-22** Where soft memory limits can be enforced (LIM-ENF-4), the system shall set `MemoryLow` on each container’s unit to the app’s `--memory-reservation` (0 when there is none), because the container’s own `memory.low` is protected only up to what its ancestors are protected for, and the unit’s `memory.low` belongs to systemd. The container’s own `memory.low`, set by `--memory-reservation` in the payload cgroup that split creates, is what protects its page cache where the cgroup2 mount lacks `memory_recursiveprot`, because the unit’s floor does not reach the container’s child cgroup without it. The system shall not set `MemoryMax` or `CPUQuota` on the unit.
* **LIM-ENF-23** Where the cpu controller is enabled on the slice (LIM-ENF-4), the system shall set `CPUWeight` on each container’s unit to the app’s `--cpu-shares` scaled by 100/1024, rounded to the nearest whole number and kept between 1 and 10000 (100 when there is none), because `--cpu-shares` only ranks a container against its siblings inside the unit, and units compete by their own `CPUWeight`.
* **LIM-ENF-24** The system shall treat a container’s limits as covering the container’s own processes only. A process started with `ea-podman bash` runs in the container’s own cgroup, because root first places the caller in the container’s unit (EA4-352 F20), so the container’s `--memory`, `--cpus` and `--pids-limit` bind it. A process started with `ea-podman cmd` uses `nsenter` as root and runs in the slice runner’s transient unit under the account’s slice, outside the container’s limits (EA4-370 T1.10). On CloudLinux neither is in the account’s LVE (LIM-ENF-37).
* **LIM-ENF-25** If ea-podman reports that user namespaces are disabled or that the host is on cgroup v1 (EA4-360), then the system shall return ea-podman’s message in the API error or the enforcement report, and shall log it, instead of a generic failure. Rootless podman does not run without user namespaces, so no limit can be applied.
* **LIM-ENF-26** The system shall run build containers with `OOMScoreAdjust=500`, so that a slice OOM (LIM-ENF-21) prefers them over app containers.
* **LIM-ENF-27** Withdrawn: ea-podman runs no detached exec (`bash` is interactive and `cmd` is `nsenter`, EA4-352 F20), so no refusal is needed.
* **LIM-ENF-28** ea-podman shall give the packaged `eapodman.slice` a CPU weight and an IO weight sized like `user.slice` and a `TasksMax` total, and shall give each account slice a default `TasksMax`. When an account’s soft memory total is set or changed, when the `MemoryLow` of one of its container units changes, or when the account is removed, ea-podman shall set the `MemoryLow` of `eapodman.slice`, as root, to the sum of the account floors, each the effective floor of its slice (the larger of its soft total and the sum of its units’ floors, LIM-ENF-3), because an account slice’s `memory.low` is protected only up to what its parent is protected for.
* **LIM-ENF-29** While an account’s usage of hard memory exceeds its total (LIM-RES-22), the system shall set `MemoryMax` on its slice to its usage, the sum of its apps’ hard memory settings (LIM-RES-9), instead of its total, so that lowering a total does not stop running apps (LIM-RES-15). When its usage is within its total again, the system shall set `MemoryMax` to the total.
* **LIM-ENF-30** The system shall keep each container’s hard memory, soft memory (`memory_reservation`) and hard CPU caps in a root-owned store, `/opt/cpanel/ea-podman/container-limits.json` (mode 0600, keyed by container name, with the keys `memory`, `memory_swap`, `memory_reservation` and `cpus`), shall write the store only from a root function, `set_container_limits_as_root`, never from an ea-podman admin action (the caller of an admin action is the account, LIM-ENF-19), and from the plugin’s adminbin only through an action that derives the account from the session, refuses a container name the account does not own, takes no account name, slice or total from the caller, and checks the figures against the account’s totals (User, then Global, then Default) and the store’s records for its other containers, with the check and the write under one root-side lock on the store, taken while the plugin holds the user’s registry lock (LIM-RES-34), and shall have ea-podman inject the caps into `podman create` before the recorded start arguments. Only `--cpu-shares` stays in the container’s recorded start arguments. If an account’s `ea-podman.json` already holds a cap flag, then ea-podman shall ignore it with a warning on each upgrade or restore, shall not import it and shall leave the file untouched. The plugin shall write every cap its allocation implies, whether or not the host can enforce it now, and ea-podman shall inject only the caps the host can enforce when the container is created (LIM-ENF-33, LIM-ENF-4a); its setter does not check swap accounting or host capability, and on cgroup v1 it only warns (at set time and at create) and never refuses.
* **LIM-ENF-31** If a cap value is one crun will not start (memory below 6m, cpus below 0.01, or `memory_swap` without `memory` or below it), then the setter shall refuse it. ea-podman accepts a reservation above the memory limit, and the system shall still reject it (LIM-RES-18).
* **LIM-ENF-32** When a backup is restored, the caps shall travel in a root-written file in the backup, and only an unrestricted restore shall bring them back, because an account can download and edit its own backup. A restore under a different username shall skip every record. If a restore leaves an app with no record in the cap store, then ea-podman shall recreate its container with no caps, because the create reads only the store and never the registry, and shall warn: a restricted restore warns that limits were not brought back, and a renamed restore warns once per skipped record. An administrator re-records the caps with `set_container_limits_as_root`. While a resource is enforceable (LIM-ENF-4) and an app has an allocation for it but its record in the cap store lacks that resource’s cap, the [API](#api) shall report that resource as not enforced for the app (LIM-ENF-9) and shall say the cap is missing, so that the gap is not silent. Hard memory lacks its cap when the record has no `memory` or no `memory_swap`.
* **LIM-ENF-33** While the host is on cgroup v2, the pinned `containers.conf` shall contain `cgroups = "split"`, and while the host is on cgroup v1 it shall not, and the system shall regenerate the config when the cgroup version changes (LIM-ENF-4a). When ea-podman creates a container, it shall read the `cgroup.subtree_control` of the account’s slice (`eapodman-<uid>.slice`) if the slice exists, and otherwise the `cgroup.controllers` of the account’s `user@<uid>.service` cgroup (its `subtree_control` lists only controllers already switched on and lags behind on a new account), which the containers run under before EA4-352, and inject only the caps that cgroup can enforce (LIM-ENF-4): it shall drop `cpus` and strip `--cpu-shares` and `-c` from the arguments it passes without the cpu controller (the recorded `ea-podman.json` stays unchanged and the weight stays out of the store), shall drop `memory` and `memory_reservation` without the memory controller, and shall drop `memory_swap` whenever it drops `memory` (LIM-ENF-31) and also where that cgroup’s `memory.swap.max` is missing (LIM-ENF-2), because on cgroup v2 a cap for a controller that is not available stops the container starting (see [Observed behavior](#observed-behavior)). The container units delegate the full controller list (`cpu io memory pids`), so the slice’s controllers are the payload cgroup’s. It shall leave the dropped caps in the store, shall warn by name for each dropped cap, so that the administrator can see which caps are not applied, and, once the EA4-352 pin has landed, shall pass no `--cgroups` flag (LIM-ENF-1, EA4-369 T1.2); before it, ea-podman still passes `--cgroups=enabled` when it injects a cap. On cgroup v1 there is no pin and no flag, which changes nothing, because v1 caps are not enforced. Every path that creates a container (install, upgrade, rollback, restore, the root sweep, and the plugin’s backfill with `upgrade --force`, LIM-RES-25) goes through this filter, so the plugin does not gate its cap writes. If neither cgroup can be read (cgroup v1, or nothing realised yet, such as a first install before the unit has started), ea-podman shall pass every stored cap through as it does today, with the existing cgroup v1 warning, because dropping them would silently uncap every first install on a host that enforces correctly. The ea-podman owner decided these rules and the filter is merged (PR #48); see the note at the top of the section for the post-EA4-352 read. The store therefore holds every cap the plugin wrote, and a host that later becomes enforceable needs only a recreate (LIM-ENF-17), not a refill. A cap takes effect only when the container is recreated (LIM-ENF-17), so while a running container’s payload cgroup value for an enforceable resource differs from the cap ea-podman would inject under this rule (not `memory_swap` where swap cannot be limited), the [API](#api) shall report that resource as not enforced for the app and that the change has not yet taken effect; a cap that is missing from the store is reported under LIM-ENF-32 and not under this rule.
* **LIM-ENF-34** The system shall clear a container’s record in the cap store only as the last step of a root-side removal that has itself uninstalled the container, and shall not offer a clear that the account can call, because an account can deregister a container without uninstalling it.
* **LIM-ENF-35** While a lowered cap is recorded and the container has not been recreated, the system shall charge the lowered figure, so the account’s running caps can exceed its totals until that recreate; the slice `MemoryMax` bounds memory, and hard CPU has no bound.
* **LIM-ENF-36** If a container has no record in the cap store, then ea-podman shall create it with no caps, so per-container caps bind only containers the plugin created.
* **LIM-ENF-37** Where the host is CloudLinux, the system shall warn the administrator in WHM that containers, their anchors and the helpers root runs as the account stay outside the account’s LVE, so the account’s LVE limits do not count their use and the account slice and per-container limits apply instead, and shall not enter any of those processes into an LVE (`PAMName=`, `pam_lve` or `lve_wrapper`).

**Swap.** `--memory-swap` is set equal to `--memory` so a container cannot use swap beyond its memory cap; otherwise podman allows up to twice the cap in total. It requires kernel swap accounting, on cgroup v1 and on v2; where it is unavailable, swap cannot be limited, and Memory limits are still enforced for memory itself.

**Slice memory cap.** When the slice reaches `MemoryMax`, the kernel may kill any process in it, including a container that is within its own allocation, and a build container (LIM-ENF-26 makes builds the preferred victims). `MemoryMax` does not cap swap: the slice’s `memory.swap.max` stays `max`, so an account that reaches `MemoryMax` is first pushed into swap and is killed only after that (LIM-ENF-2 bounds swap per container only). On Ubuntu’s podman (3.4.4 and 4.9.3) a killed conmon can leave the container down until `ea-podman upgrade --force` or `restart` (EA4-352 F15, accepted in T0.4); in slice OOM tests the kernel killed the allocating process, never conmon. LIM-RES-15 requires that lowering a total does not stop running apps, so while an account is in overage the cap follows its usage, not its total (LIM-ENF-29).

**Hard limits** are absolute amounts, so summing them against a user’s total means exactly what it says, on either cgroup version.

**Soft memory** protection is hierarchical on cgroup v2: a container’s `memory.low` is effective only up to the protection set on its parent cgroups. Enforcement therefore sets a root-side floor (`MemoryLow`) on the account’s slice (`eapodman-<uid>.slice`), matching the user’s soft total. The floor does not reach a container below an intermediate cgroup unless the cgroup2 mount has `memory_recursiveprot` (readable from `/proc/self/mountinfo`) or the container’s own cgroup carries a floor. On cgroup v2 containers run split (LIM-ENF-1), so each has its own payload cgroup, and its `--memory-reservation` sets `memory.low` there (LIM-ENF-22). With that, every level from `eapodman.slice` down carries a floor and protection does not depend on `memory_recursiveprot`. Missing any level removes it: a container without its own floor, or an `eapodman.slice` without one, lost its page cache under pressure in the AlmaLinux 8.10 test (see Observed behavior). By the same rule, the floor set on `user-<uid>.slice` before EA4-352 protected nothing, because `user.slice` has no `MemoryLow` by default. Floors are best effort and depend on the kernel (EA4-352 F13). Under host-wide pressure from outside the slices, a floor held on kernels without multi-gen LRU (EL8, Ubuntu 22.04) and did not hold where it is on (EL9, EL10, Ubuntu 24.04; `/sys/kernel/mm/lru_gen/enabled` = `0x0007`, also the default on CloudLinux 9 and 10); turning it off restored the floor on EL9 and Ubuntu 24.04. Against pressure inside the account’s slice the floors held on every non-CloudLinux v2 host, MGLRU or not, so a floor protects a container against its own account, not against the rest of the host. On CloudLinux page cache is not charged to the writer’s cgroup, so there is nothing to protect (see Observed behavior). The system keeps `MemoryLow` and does not use `MemoryMin`, which holds under MGLRU but is a hard reservation an account could inflate through `--memory-reservation`. The public docs must not promise a guaranteed amount on any platform. On cgroup v1, the soft limit protects nothing; the kernel only uses it under system-wide memory pressure, reclaiming first from cgroups furthest over their soft limit.

**Soft CPU** is a ratio, not an amount, on either cgroup version (`--cpu-shares`, `cpu.weight` on v2, `cpu.shares` on v1). Shares only divide contested CPU among siblings in the same parent cgroup. An account’s containers and its builds all run in its slice (LIM-ENF-18), so they are siblings, and a container’s weight ranks a user’s apps, and their build container, against each other, and only while they compete for CPU. Without the slice they would compete across accounts and system services. A stopped app drops out of the ranking. A weight is therefore not a guarantee of any amount of CPU, and it gives no protection from other accounts. Summing shares against a total does not correspond to a quantity of CPU, so a weight has no total, and the user picks one of five fixed values instead of a raw share number (LIM-RES-35, LIM-RES-37). Like hard CPU, a weight applies only where the cpu controller is enabled on the slice (LIM-ENF-4). Because `--cpu-shares` alone only ranks a container against its siblings inside its unit, the unit carries the equivalent `CPUWeight` (LIM-ENF-23). A user who needs a finer value than the five names can set `--cpu-shares` in their own `ea-podman.json`. It is passed unchanged, applies at the next recreate, and is reported as `custom` (LIM-RES-40, LIM-RES-41). This is an advanced option and is documented as such.

**What the per-container caps guarantee.** Per-container caps are enforced at create through ea-podman. They stop an account changing the caps of a container the plugin created through ea-podman, and bind only those containers (LIM-ENF-36). They are not a boundary against a determined account: on cgroup v2 the account owns its container’s cgroup and can raise its own `memory.max` (verified on AlmaLinux 10), and an account with an unrestricted shell can run `podman` directly. ea-podman pins `CONTAINERS_CONF` (LIM-ENF-1), so an account-owned `~/.config/containers/containers.conf` is ignored. The account still owns its libpod database, so from inside the cage it could change a container’s OCI runtime or hooks, which the pin does not close (EA4-352 F4). Account-level enforcement comes from the slice that root sets (LIM-ENF-19, LIM-ENF-21), for memory only: hard CPU has no account-level ceiling (LIM-ENF-21), and on CloudLinux the account’s LVE does not count them (LIM-ENF-37). The backup and restore behavior is LIM-ENF-32.

**cgroup v1 hosts.** Rootless podman cannot apply resource limits on cgroup v1; it ignores them with a warning. Web Apps containers are rootless, so on v1 hosts none of these limits are enforced, and the API must not report them as applied. The v1 column applies only to rootful containers. Web Apps is still allowed on such hosts, but only after the administrator explicitly acknowledges that limits are not enforced (LIM-ENF-8). The administrator can get enforcement by moving the host to cgroup v2, either by a distro that defaults to it or, on EL8, by a kernel boot parameter and a reboot. Cgroup v2 alone is not enough: the controller for each resource (memory for Memory, cpu for CPU) must also be enabled on the account’s slice (`eapodman-<uid>.slice`). The slice itself is not delegated; the services inside it keep `Delegate=`. EA4-352 T0.2 (P0-4) found the cpu, io, memory and pids controllers in `cgroup.subtree_control` of `eapodman.slice`, the account’s slice and the unit, and received by the container, on every v2 host. A v2 host can still lack a controller, for example where a unit’s delegation is narrowed (the `Delegate=pids` run in Observed behavior; LIM-ENF-33 filters those caps), and can then enforce Memory limits and not CPU limits. Moving off the user service manager does not change the v1 limitation: containers stay unenforced on cgroup v1.

**CloudLinux.** On CloudLinux, account-wide limits can come from LVE. That is not a per-app Web Apps limit, and it is deliberately left out of the per-limit warning in LIM-ENF-7, and has its own WHM warning (LIM-ENF-37); the public-facing page that the warning links to covers it (LIM-ENF-10). The system does not put Web Apps processes in the account’s LVE (EA4-352 F18, decided: limits win). Tested on CloudLinux 8, 9 and 10, a plain unit is not in an LVE, and a process entered into the LVE through `PAMName=` or `lve_wrapper` sits in the LVE’s cgroup, outside the account slice, so the slice’s `MemoryMax`, weights and floor do not apply to it, and podman cannot start a container with per-container limits there, because the LVE cgroup is root-owned and no controller can be enabled in it (see Observed behavior). So the account slice and the per-container limits apply to Web Apps processes, the LVE limit does not, and WHM says so (LIM-ENF-37). CloudLinux’s view, and whether a later LVE could charge a delegated subtree without moving processes, is a question for CloudLinux (EA4-389) and does not change this.

### App count

App count doesn’t govern resources — the totals above do. It is limited only because each app uses a port from a pool shared by every account on the server, so one account must not be able to exhaust it. Resolves in this precedence: **User → Global → Default**.

1. **Default** — the built-in maximum apps per user, shipped with Web Apps.
1. **Global** — this server’s maximum apps per user.
1. **User** — this user’s maximum, set on their WHM account package.

* **LIM-CNT-1** The system shall resolve a user’s maximum app count in the precedence User, then Global, then Default, using the first level that has a value.
* **LIM-CNT-2** When a deploy is requested, the system shall count a slot as used immediately.
* **LIM-CNT-3** When an app is deleted, the system shall release its slot.
* **LIM-CNT-4** When a deploy fails or is cancelled, the system shall release the slot reserved for it.
* **LIM-CNT-5** When a maximum is lowered below the current count, the system shall not stop running apps.
* **LIM-CNT-6** While a user’s count is not under their maximum, the system shall refuse new deploys.
* **LIM-CNT-7** If the server’s port pool is exhausted, then the system shall fail the deploy with a clear error, even when the user is under their count.

### Adapter recommendations

* **LIM-REC-1** Each [Adapter](#adapters) shall specify a recommended minimum CPU and Memory for its [App Type](#app-types), and shall not specify a CPU weight.
* **LIM-REC-2** If an app’s setting is below the recommended minimum, or the remaining total cannot cover it, then the system shall warn the user.
* **LIM-REC-3** The system shall not block, on account of a recommendation, a deploy that otherwise fits.

### Standalone limits

Set at a single level, no cascade.

1. **Global** — Web Apps feature available on this server.
   * A `/var/cpanel/feature-flags/NAME` file that the API package installs.
1. **User** — Web Apps feature on or off for this user.
   * Driven by WHM account packages + feature lists.

* **LIM-STD-1** The system shall resolve each standalone limit at a single level, with no cascade.
* **LIM-STD-2** The API package shall install the `/var/cpanel/feature-flags/NAME` file, and the system shall treat Web Apps as available on a server only when that file is present.
* **LIM-STD-3** The system shall treat Web Apps as available to a user only when the feature is on for that user, as set by WHM account packages and feature lists.

### Observed behavior

Unless a bullet says otherwise, checked by hand on 2026-10-26 on one CloudLinux 10 host (systemd 257, podman 5.8.2, 2 CPUs, 2 GB RAM), using root-owned `User=` units with `Delegate=yes` in `eapodman-<uid>.slice` under `eapodman.slice`. These are hand-built units, not the packaged ones, and each result is one run.

* **cgroup v1.** The host booted on v1 through its tuned profile. A rootless container started with `--memory 64m --cpus 0.5 --cpu-shares 512` printed `Resource limits are not supported and ignored on cgroups V1 rootless systems`, and `podman inspect` showed memory, CPU quota and shares all 0. This matches the cgroup v1 paragraph. Rootless podman also needed `user.max_user_namespaces` above its CloudLinux default of 0. The same warning and Memory 0 appeared on a CloudLinux 8 host (podman 4.9.4, CageFS), reported in CPANEL-58034. On that host `user@<uid>.service` was masked, so no rootless container could be started there. A start on cgroup v1 was tested on AlmaLinux 8.10 (see the next two bullets).
* **Rootless start on cgroup v1 (AlmaLinux 8.10, 2026-10-30).** One AlmaLinux 8.10 host (podman 4.9.4, back on cgroup v1) ran `podman run -d --cgroup-manager=cgroupfs --memory 64m --cpus 0.5 --cpu-shares 512` as `eatest` from a transient system unit with `User=` and `Delegate=yes`. With `--cgroups=enabled` and with no `--cgroups` flag the container started and ran, printed `Resource limits are not supported and ignored on cgroups V1 rootless systems`, and `podman inspect` showed Memory, NanoCpus and CpuShares all 0. With `--cgroups=split` the container was created but failed to start with `mkdir /sys/fs/cgroup/pids/system.slice/<unit>/runtime: permission denied`. One host and one run each.
* **Account `containers.conf` under a unit (AlmaLinux 8.10, 2026-10-30).** On cgroup v2, a podman run from a transient system unit with `User=` and `Delegate=yes` read the account’s `~/.config/containers/containers.conf`: with `runtime="/nonexistent/runtime"` in it, `podman create` failed with `no valid executable found for OCI runtime`. With `CONTAINERS_CONF` pointed at a root-owned file the account’s file was ignored and `podman create` worked. With `XDG_CONFIG_HOME` pointed at a root-owned empty directory `podman create` failed with `mkdir <dir>/cni: permission denied` (the EL8 CNI finding), so that pin did not show whether the file was read. One host and one run each.
* **cgroup v2 profile.** The host moves to v2 by switching to the `cloudlinux-default-cgv2` tuned profile (`cgroup_no_v1=all`) and rebooting.
* **Controllers.** On v2 the parent and account slices had `cpuset cpu io memory pids` enabled. The container unit’s cgroup received them once podman created its child cgroup. In the seven-OS run (EA4-357) the controllers were enabled on the slice on all seven hosts.
* **`--cgroups=enabled` with the split pin (AlmaLinux 10.2, CloudLinux 8.10 and 9.8, cgroup v2, 2026-10-30).** A system unit with `User=eatest`, `Delegate=yes` and `--cgroup-manager=cgroupfs` (on all three hosts) ran `podman run --memory 64m --cpus 0.5` with `CONTAINERS_CONF` pinned to `cgroups = "split"`, one run per case. On CloudLinux 9.8 (podman 5.8.2) `--cgroups=split` and no flag gave a `libpod-payload-<id>` cgroup with `memory.max` 67108864 and `cpu.max` `50000 100000`. `--cgroups=enabled` started but stayed in the unit’s cgroup with `memory.max` `max` and `cpu.max` `max`, with no error (seen without the pin). The same cases on AlmaLinux 10.2 (podman 5.8.2, crun, system unit with `--cgroup-manager=cgroupfs`, which is what the EA4-352 plan uses) gave the same result, including with the pin: `enabled` left `memory.max` and `cpu.max` at `max` and the pin did not apply. Run as the account in its own `user@` session with podman’s default systemd cgroup manager (the path ea-podman’s own live test used), `enabled`, `split` and no flag all enforced `memory.max` 67108864 and `cpu.max` `50000 100000`. The two setups differ in two ways at once, the cgroup manager and the unit type, and one run on one host does not separate them: `enabled` enforced in the `user@` session and not in the cgroupfs system unit, and EA4-352 units are the second. On CloudLinux 9.8 the `user@` path could not be tested (no `cpu` controller delegated to `user@`, then bus errors), and on CloudLinux 8.10 the user manager does not start on cgroup v2 even when unmasked (`Failed to determine supported controllers: No such process`). On CloudLinux 8.10 (podman 4.9.4, runc) `--cgroups=split` and no flag with the pin gave the same payload cgroup and limits, while `--cgroups=enabled` failed to start with "rootless needs no limits + no cgrouppath when no permission is granted for cgroups". Without the pin, no flag also failed on CloudLinux 8.10 and was not enforced on CloudLinux 9.8. So the flag overrides the pin, and `enabled` did not enforce caps under cgroupfs system units on v2. Not run against ea-podman code.
* **A cap for a missing controller (AlmaLinux 10.2, CloudLinux 9.8 and 8.10, cgroup v2, 2026-11-02 and 2026-11-03).** One run each in a system unit with `User=`, the cgroupfs manager and `cgroups = "split"` pinned, raw podman, not ea-podman code. AlmaLinux 10.2 and CloudLinux 9.8 had podman 5.8.2 with crun, CloudLinux 8.10 had podman 4.9.4 with runc. With `Delegate=yes`, `--memory 64m --cpus 0.5` started on all three hosts and was enforced on AlmaLinux 10.2 (`memory.max` 67108864, `cpu.max` `50000 100000`); the CloudLinux runs recorded only that it started. With `Delegate=pids`, so that the unit saw `memory pids` and no `cpu`, the same flags created the container but did not start it: crun reported `controller 'cpu' is not available under .../libpod-payload-...` (AlmaLinux 10.2 and CloudLinux 9.8), and runc reported `error setting cgroup config ... cpu.max: no such file or directory` (CloudLinux 8.10). The same failure came from `--cpu-shares 512` alone on all three hosts (runc named `cpu.weight`) and from `-c 512` on CloudLinux 9.8 and 8.10. With `Delegate=yes` and `--cpu-shares 512` alone, AlmaLinux 10.2 started the container with `cpu.weight` 59. With `Delegate=pids` and no limit flags, the container started on all three hosts. A non-root user could read the payload cgroup’s `memory.max` and `cpu.max` (mode 0644) on AlmaLinux 10.2. On AlmaLinux 10.2 with a working user manager, a non-root user could also read the `user@<uid>.service` cgroup’s `cgroup.subtree_control` (`cpu memory pids`) and `cgroup.controllers` (`cpuset cpu io memory pids`). Not tested: no controller at all, cgroup v1, Ubuntu, the `user@` cgroup on CloudLinux (the user manager does not start there), and the first-install case where nothing is realised yet.
* **`--cgroups=split`.** Without it, `podman inspect` showed `--memory 64m` and a 50000 CPU quota, but the container process sat in the unit’s own cgroup, with `memory.max` and `cpu.max` at `max`. Nothing was enforced. With it, the payload cgroup under the unit had `memory.max` 64M, `memory.low` 32M (from `--memory-reservation`), `memory.swap.max` 64M, `cpu.max` `50000 100000` and `cpu.weight` 59 (from `--cpu-shares 512`).
* **Slice `MemoryMax`.** With `MemoryMax` at 40M on the account slice, a container that allocated 50 MB thrashed (about 105 MB went to swap) and was killed by the OOM killer (exit 137). The slice’s `memory.swap.max` stayed `max`.
* **`memory_recursiveprot`.** The cgroup2 mount was `rw,nosuid,nodev,noexec,relatime`, without `memory_recursiveprot`. Whether `MemoryLow` protects under pressure was not measured here, and the parent’s `MemoryLow` was not set to the sum of the floors in this test; the AlmaLinux 8.10 bullets below measured it.
* **LVE membership.** A container started from a plain unit was not in an LVE: a CPU burn in it moved the LVE’s CPU counter by 0, while a `lve_wrapper` burn moved it by about 2.5 s, and the user’s 200M LVE memory limit did not stop a 300 MB allocation. Both `ExecStart=/usr/bin/lve_wrapper <command>` and `PAMName=` pointing at a PAM file with `session required pam_lve.so 500 1` put the process in the user’s LVE (`/lvub/lve<uid>`), where the LVE enforced its own limit (a 250 to 300 MB allocation against 200M was OOM-killed) and the unit’s own cgroup was empty. The earlier exec failure (status 203) under `PAMName=` was the command path being invisible inside CageFS, not a `pam_lve` fault (`id` ran fine under `PAMName=`, with and without `Delegate=yes`). Entering the LVE as a CageFS user also enters the cage, where `podman` and host paths are not visible.
* **LVE and the slice (EA4-358 question: does the CloudLinux problem survive root-owned `User=` units?).** There is no user manager left to break, but the problem moves: a slice `MemoryMax` of 100M did not trigger for a 120 MB allocation inside an LVE with a 200M limit, so the slice’s `MemoryMax` does not apply to a process in an LVE (weights and floor follow by the same rule and were not measured). Unit control differs by route: `systemctl stop` of a unit run through `lve_wrapper` left the process running, while the `PAMName=` unit stopped cleanly. The `systemctl stop` result was first recorded on a CloudLinux 10 host and repeated on 2026-11-02 on CloudLinux 9.8 and 8.10 (one run each, `sleep 300` as the unit’s process, `User=` and `Delegate=yes`): the `lve_wrapper` unit’s `sleep` sat in the LVE’s cgroup and was still running after `systemctl stop` (the unit showed inactive), while the `PAMName=ea-podman` unit’s `sleep` was gone and a plain unit’s `sleep` in `system.slice/<unit>` was gone too. On CloudLinux 8.10 the first user could not enter its LVE (`Can’t alloc ve #1001`, `lve_first_init: res init -17`, the state described under CageFS below), so a fresh user was used.
* **Podman inside the LVE.** With CageFS disabled for the user and the pinned `cgroups = "split"` and `cgroup_manager = "cgroupfs"`: a plain unit ran a container; a unit with `PAMName=` failed with `mkdir /sys/fs/cgroup/lvub/lve<uid>/runtime: permission denied`, because podman creates its cgroup under the process’s current cgroup, which is the root-owned LVE cgroup and not the unit’s delegated one; a unit run through `lve_wrapper` failed with `newuidmap: write to uid_map failed: Operation not permitted`, for a cause not determined. This is one host, one user and one run each, on podman 5.8.2 and cgroup v2.
* **P0-6 re-run with the kit (2026-10-29).** A second CloudLinux 10 host (kmod-lve loaded, cgroup v2, podman 5.8.2, systemd 257), first without CageFS, with `PAMName=ea-podman` added to the kit's anchor and container units. (1) The plan's PAM file, with only `pam_lve` and `pam_limits` session lines, fails every unit with `status=224/PAM` (`Failed to set up PAM session`), because systemd also runs the `account` stack and an empty one is refused. With `account required pam_permit.so` added, the unit starts and `pam_lve` logs `User <name> entered LVE(<uid>)`. (2) The process then sits in `/lve.slice/lvub/full/lve<uid>` and not in `eapodman-<uid>.slice`. (3) `podman start` of a container created with `--memory` fails with `mkdir .../lve<uid>/runtime: permission denied`, because the LVE cgroup is owned by root. After a `chown` of that cgroup to the account, it fails with `crun: open memory.max for writing: No such file or directory`: the LVE cgroup is a domain cgroup that holds processes, so no controller can be enabled for children (`echo +memory > cgroup.subtree_control` returns `Operation not supported`). (4) With the same `chown`, a container created with no limits did run, and its processes were inside the LVE. So under the LVE route podman can run only without per-container limits.
* **Double limit, real units.** With `MemoryMax=100M` on `eapodman-<uid>.slice`, a process started in that slice through `PAMName=ea-podman` allocated 300M without being limited (it was in the LVE cgroup); the same command without `PAMName=` hit 100M and swapped. A `PAMName=` process asking for 1100M was killed at the LVE’s 1024M `pmem`. So when the LVE’s cgroup is not below the slice, only the LVE binds the process: a cap binds a process through the cgroup it is in and that cgroup’s ancestors.
* **CageFS (CloudLinux 10, 9 and 8).** With CageFS enabled for a fresh user, a `PAMName=ea-podman` process entered the LVE and also the cage’s mount namespace, where `/usr/bin/podman`, `/etc/eapodman-test` and `/run/ea-podman` do not exist. On CloudLinux 9.8, podman, crun, conmon and `shadow-utils` were added to the cage (`cagefsctl --addrpm`), `/run/ea-podman` was added to `cagefs.mp` and the pinned config was moved under it (`/etc/eapodman-test` stayed invisible even when listed), and the anchor still failed with `Error: no such file or directory`: inside the cage there is no `/sys/fs/cgroup` (`/sys/fs` does not exist) and no `/etc/containers`, so podman and crun cannot manage cgroups there at all. CageFS accounts would need to be excluded from the cage or the cage changed, in addition to the LVE problem. A user that had run podman in its LVE after a `chown` of the LVE cgroup could not enter the LVE again on CloudLinux 10 and 8 (`Can’t alloc ve`, `lve_first_init: res init -17`): its `lve<uid>` cgroup would not remove (`rmdir: Directory not empty`, with no child cgroups and no processes). Not understood; a new user or a reboot avoided it.
* **CloudLinux 9.8 and 8.10 repeats (2026-10-29).** Both gave the same results as the second CloudLinux 10 host: the kit passed with plain units outside the LVE; `PAMName=ea-podman` needed the `account` line; the process entered `lve.slice/lvub/full/lve<uid>`; `podman start` failed with `mkdir ... permission denied`, and after a `chown` with a missing `memory.max` (runc on 8.10: `cannot enter cgroupv2 ... with domain controllers -- it is in an invalid state`); `cgroup.subtree_control` refused `+memory`; slice `MemoryMax=100M` did not limit a 300M allocation by the LVE process, and 1100M was killed at the LVE’s 1024M. Differences: `pam_lve` was not installed on either host, and every `PAMName=` unit failed with `PAM unable to dlopen(pam_lve.so)` until the package was installed. CloudLinux 8.10 (podman 4.9.4, systemd 239) also needed more to run at all: after the move to cgroup v2 through the tuned profile, `kmodlve` failed to load on the shipped 4.18.0-372 kernel (`failed to mount cgroup(cpu,cpuacct)`) and loaded only after `kernel` 4.18.0-553 and `kmod-lve` 2.1-80 were installed, and the kit’s anchor failed on the pinned `XDG_CONFIG_HOME` (`mkdir /etc/eapodman-test/empty/cni: permission denied`), worked around by making that directory writable to the account.

* **No LVE setting found that fixes this.** `lve_user_setup` (the one runtime-writable module parameter that looked relevant) made no difference: the LVE cgroup stayed root-owned and podman still failed on `mkdir`. `lvectl release <pid>` run as root moved the process to `lve.slice/lvub/full/default`, not back to the unit’s cgroup. A process is in one cgroup on v2, so it cannot be in the LVE’s cgroup and the slice’s at once; the next bullet covers an LVE cgroup nested below a slice.
* **`lve_cgroup_root` (CloudLinux 9.8).** This module parameter (set at load, through `/etc/modprobe.d` and a reboot) moves where LVE creates its cgroups. With `lve_cgroup_root=eapodman.slice` the account's LVE cgroup became `/eapodman.slice/lvub/full/lve<uid>`, and a `MemoryMax=100M` on `eapodman.slice` then killed a 300M allocation by the `PAMName=` process (no cap: it ran). So a parent slice's limit does bind a nested LVE cgroup. That does not fix podman: the LVE cgroup is still root-owned (`mkdir .../lve<uid>/runtime: permission denied`), and the setting is host-wide: every account's LVE would nest under that one slice, not only the accounts that run Web Apps, and it is one shared slice, not `eapodman-<uid>.slice` per account.
* **Slice `MemorySwapMax`.** On the first CloudLinux 10 host, a plain process allocating 60 MB in a slice with `MemoryMax` 40M was pushed to about 37M of swap and survived without a swap cap. With `MemorySwapMax=0` it was OOM-killed at once with no swap used, and with `MemorySwapMax=20M` it was OOM-killed with swap held at 19.7M. This was a plain process, not a container.
* **Seven-OS kit run (EA4-357, 2026-10-27).** The EA4-352 test kit was run on Ubuntu 24.04, AlmaLinux 8.10, 9.8 and 10.2, and CloudLinux 8, 9 and 10 with CageFS, all on cgroup v2. It is hand-built units that follow the plan, not product code. On all seven the per-container hard cap held (a 400M allocation succeeded, a 600M one was OOM-killed, no swap used) and `user@<uid>` stayed inactive. CPU between units followed the units’ `CPUWeight` (the 1 : 2 : 0.5 ratio held, looser on two hosts), and podman 4 and 5 write different `cpu.weight` values for the same `--cpu-shares` (39/79/20 against 100/174/59), which does not matter between units.
* **Unit floor on the seven hosts.** With the unit’s `MemoryLow` set (pressure inside the account’s slice), web’s page cache held at about 250M against a 256M floor on Ubuntu 24.04, AlmaLinux 9 and AlmaLinux 10, and the control run (no unit floor) dropped it to about 165M. On AlmaLinux 8.10 it dropped from 400M to 0M with the floor set, which disagrees with the plan’s own run on AlmaLinux 8.10 (400M to 251M); the AlmaLinux 8.10 bullet below reproduces that loss when a level of the floor is missing. On the three CloudLinux hosts page cache written by root or by the account was not charged to the writer’s cgroup (0M in it and in `lve.slice`), so the floor test could not be run there. Only page cache was observed; protection of anonymous memory on CloudLinux was not tested.
* **Floor shape on AlmaLinux 8.10 (2026-10-30).** One AlmaLinux 8.10 host (kernel 4.18.0-553, systemd 239, podman 4.9.4, runc 1.2.9, 2 CPUs, 4 GB RAM, 1 GB swap) on cgroup v2, with `memory_recursiveprot` off (the boot default) unless stated. A service held 400M of page cache while a sibling wrote 2.5G inside a 1G parent (`MemoryMax`), or, for host-wide pressure, while a 9G write ran in another top-level slice. Protected memory afterwards: unit floor plus account-slice floor 401M; account-slice floor only 30M (401M with `memory_recursiveprot` on); unit floor with no slice floor 30M, with it on or off; no floor 30M. Host-wide, with `memory_recursiveprot` on: parent `MemoryLow` 400M held 400M, no parent floor left 29M. With the process in a child cgroup of a delegated unit (the split shape) and every level at 400M: 25M when the child had no floor and `memory_recursiveprot` was off, 399M with it on, and 400M either way when the child had `memory.low` 400M. With real rootless podman under a `User=` unit with `Delegate=yes` and `--cgroups=split`: a plain container had payload `memory.low` 0 and kept 27M; with `--memory-reservation 400M` the payload had `memory.low` 419430400 and kept 400M. One host, one container, one run each, page cache only.
* **CPU between accounts (AlmaLinux 8.10).** Account weights 100 and 100, units 100 and 400 in account A, one busy loop each pinned to one CPU for 20 s: A’s units got 10% and 39%, B’s unit 49%. Weights rank units inside an account and accounts against each other. One run.
* **LVE on the seven hosts.** On all three CloudLinux hosts every process of the unit sat under `/eapodman.slice/...` and `lveps` showed nothing for the account, which matches the LVE bullets above. `PAMName=` was not tested in that run. Fresh CloudLinux 10 installs set `user.max_user_namespaces=0`, which stops rootless podman altogether. On EL8 hosts with podman 4.9.4 and the CNI backend the pinned `XDG_CONFIG_HOME` broke the anchor unit (also seen on the CloudLinux 8.10 host above); that is ea-podman’s to fix.
* **`podman exec` placement.** EA4-352 T0.8 (F20) replaced F14: root places the `ea-podman bash` caller in a leaf of the container’s unit, so the exec lands in the container’s payload cgroup, while `ea-podman cmd` (`nsenter` as root) stays in its caller’s cgroup (measured before EA4-370 T1.10, which puts it in the slice runner). Reproduced on Ubuntu 24.04 (podman 4.9.3, crun 1.14.1), one run each: an exec from outside the unit failed with `Permission denied` (exit 126), a placed exec ran in the payload cgroup, a 400 MiB allocation in it was OOM-killed under `--memory=256m --memory-swap=256m` (exit 137), and an `nsenter` process stayed in its caller’s cgroup. With `--memory` and no `--memory-swap` the same allocation survived, because the host had swap.

### Acceptance criteria

Each criterion cites the requirements it verifies. Values match the [Examples](#examples).

1. **Total cascade** (LIM-RES-4, LIM-RES-5)
   * GIVEN Default memory is 2048 MiB, Global is 4096 MiB, and the user has no User value
   * WHEN the user’s effective memory total is resolved
   * THEN it is 4096 MiB.
   * GIVEN the same, and the user’s package sets 512 MiB
   * WHEN it is resolved
   * THEN it is 512 MiB, lower than both broader levels.
1. **Deploy fits** (LIM-RES-10, LIM-RES-12)
   * GIVEN a user with a 2048 MiB hard memory total and 1536 MiB already allocated
   * WHEN they deploy an app with 512 MiB
   * THEN the deploy is accepted and 2048 MiB is counted as used immediately, before the build finishes.
1. **Deploy does not fit** (LIM-RES-10, LIM-RES-24)
   * GIVEN the same user
   * WHEN they deploy an app with 768 MiB
   * THEN the deploy is refused, nothing is allocated, and the error identifier names the hard memory limit.
1. **Concurrent deploys** (LIM-RES-12, LIM-RES-34, LIM-CNT-2)
   * GIVEN 512 MiB remaining and two simultaneous deploy requests of 512 MiB each
   * WHEN both are processed
   * THEN the second request waits on the user’s registry lock until the first’s reservation is saved, re-checks against the reduced remainder of 0 MiB, and is refused with `limit_exceeded` and `error_limit` of `memory_hard`; exactly one is accepted.
   * GIVEN one app slot remaining and two simultaneous requests from the same user
   * WHEN both are processed
   * THEN the second request waits on the lock the same way, finds no slot left, and is refused with `limit_exceeded` and `error_limit` of `app_count`; exactly one is accepted, and no request is accepted on a check made before the other’s reservation was saved.
1. **Release on failure** (LIM-RES-13, LIM-RES-14, LIM-CNT-3, LIM-CNT-4)
   * GIVEN an accepted deploy that then fails or is cancelled, or a deployed app that is deleted
   * WHEN that happens
   * THEN its memory, CPU and app slot are released.
   * GIVEN a first deploy that fails after its container was created
   * WHEN the failure is recorded
   * THEN the plugin’s reservation is released, and the cap-store record stays charged until the app is retried or deleted (LIM-RES-14).
1. **Change an allocation** (LIM-RES-11)
   * GIVEN an app with 512 MiB and 512 MiB remaining in the total
   * WHEN the user raises it to 1024 MiB
   * THEN the change is accepted, because the app’s own 512 MiB counts as available; raising it to 1280 MiB is refused.
1. **Memory change on a running app** (LIM-RES-11, LIM-ENF-17)
   * GIVEN a running app using 200 MiB with a 512 MiB hard memory limit
   * WHEN the user lowers its hard memory to 128 MiB and the change fits the rules
   * THEN the change is accepted and recorded, the response reports that it has not yet taken effect, and the running container keeps its 512 MiB limit and keeps running until it is recreated.
1. **Lowered total** (LIM-RES-15, LIM-RES-16, LIM-RES-22, LIM-RES-23, LIM-ENF-29)
   * GIVEN usage of 2048 MiB
   * WHEN the user’s total is lowered to 1024 MiB
   * THEN no running app is stopped, `MemoryMax` on the account’s slice stays at the usage of 2048 MiB (LIM-ENF-29), the API reports an overage of 1024 MiB, and new deploys are refused until usage is at or under the total, at which point `MemoryMax` becomes 1024 MiB.
1. **Invalid values** (LIM-RES-17, LIM-RES-18)
   * GIVEN any limit value of 0 or below, a hard memory limit below 6 MiB, a CPU limit below 0.01, an app with a soft memory limit of 768 MiB and a hard limit of 512 MiB, or a user with a soft memory total of 3072 MiB and a hard total of 2048 MiB
   * WHEN it is submitted
   * THEN it is rejected.
1. **One build at a time** (LIM-RES-32, LIM-RES-33)
   * GIVEN a user whose app A is building and who has room in their totals
   * WHEN they deploy app B
   * THEN the deploy is refused with the error category `build_in_progress`, no allocation or slot is reserved, and A’s build continues.
   * GIVEN A’s build then finishes
   * WHEN they deploy app B again
   * THEN it is accepted.
1. **Soft memory fits** (LIM-RES-3, LIM-RES-10, LIM-RES-24)
   * GIVEN a user with a 1024 MiB soft memory total and 768 MiB of soft memory allocated
   * WHEN they deploy an app with a 256 MiB soft limit that fits their hard total
   * THEN the deploy is accepted.
   * GIVEN the same user
   * WHEN they deploy an app with a 384 MiB soft limit
   * THEN the deploy is refused, and the error identifier names the soft memory limit.
1. **Soft memory enforcement** (LIM-ENF-1, LIM-ENF-3)
   * GIVEN an enforced host and a user with a 1024 MiB soft memory total
   * WHEN an app starts with a 512 MiB hard and 256 MiB soft memory limit
   * THEN the container’s payload cgroup has `memory.max` 512 MiB, `memory.swap.max` 512 MiB and `memory.low` 256 MiB, and `MemoryLow` on the account’s slice, `eapodman-<uid>.slice`, is 1024 MiB.
1. **Account slice** (LIM-ENF-18, LIM-ENF-19, LIM-ENF-20, LIM-ENF-21, LIM-ENF-24, LIM-ENF-29)
   * GIVEN an account with a deployed app that is building another
   * WHEN its container unit, its anchor unit and the build are inspected
   * THEN all three are in `eapodman-<uid>.slice`.
   * GIVEN the account itself
   * WHEN it tries to set a slice property through an admin action
   * THEN it is refused, because no such action exists; `units::set_slice_properties` called with a property outside the four allowed, or an invalid value, is also refused.
   * GIVEN a slice with persisted properties
   * WHEN the account is removed and later a new account reuses the uid
   * THEN `/etc/systemd/system.control/eapodman-<uid>.slice.d/` is gone and the new account has no inherited limits.
   * GIVEN a host where hard memory limits can be enforced and a user with a hard memory total of 2 GiB
   * WHEN the total is changed to 4 GiB
   * THEN `MemoryMax` on `eapodman-<uid>.slice` is 4 GiB at once, no `CPUQuota` is set on it, and running containers are not recreated.
   * GIVEN a container started with a 512 MiB hard memory limit and a swap cap equal to it
   * WHEN the account runs `ea-podman bash` and allocates 600 MiB
   * THEN the process runs in the container’s own cgroup and is OOM-killed by the container’s limit.
   * GIVEN the same container
   * WHEN the administrator runs `ea-podman cmd`
   * THEN the process runs in the slice runner’s transient unit under `eapodman-<uid>.slice`, outside the container’s limit (LIM-ENF-24).
1. **CPU weight** (LIM-RES-19, LIM-RES-35, LIM-RES-36, LIM-RES-37, LIM-RES-38)
   * GIVEN a user with 0.5 CPU remaining
   * WHEN they deploy an app with 0.5 CPU and `cpu_weight` of `high`
   * THEN the deploy is accepted, the container’s recorded start arguments hold `--cpu-shares=2048`, the API reports `high`, the remaining CPU becomes 0.0, and the weight is not counted anywhere in usage or overage.
   * GIVEN a deploy that gives no `cpu_weight`
   * WHEN it is accepted
   * THEN the start arguments hold `--cpu-shares=1024` and the API reports `normal`.
   * GIVEN a request with `cpu_weight` of `turbo`, or of `custom`
   * WHEN it is submitted
   * THEN it is rejected and nothing is allocated.
1. **Granular CPU weight in ea-podman.json** (LIM-RES-40, LIM-RES-41, LIM-ENF-5, LIM-ENF-16)
   * GIVEN a user who has set `--cpu-shares=3000` in their app’s `ea-podman.json`
   * WHEN the app is redeployed
   * THEN the container starts with `--cpu-shares=3000`, the value is not rewritten, and the API reports `cpu_weight` of `custom` and `cpu_shares` of 3000.
   * GIVEN the same app
   * WHEN the user then changes its weight to `low` through the API
   * THEN the start arguments hold a single `--cpu-shares=512`, the 3000 is gone, and the API reports `low`.
   * GIVEN an account-controlled config containing `--cpu-shares=3000`
   * WHEN ea-podman reads it
   * THEN it is accepted.
1. **CPU weight on a running app** (LIM-ENF-16)
   * GIVEN an enforced host and a running app at `normal`
   * WHEN the user changes it to `very_high`
   * THEN the recorded start arguments hold `--cpu-shares=4096`, and the running container is updated to 4096 shares.
   * GIVEN the live update fails
   * WHEN the change is accepted
   * THEN the recorded value is still saved, the response reports that the weight has not yet taken effect, and it applies at the next recreate.
1. **Build container weight** (LIM-RES-39)
   * GIVEN an enforced host
   * WHEN an app is built
   * THEN the build container runs with `--cpu-shares=512`, whatever weight the app has.
1. **App count** (LIM-CNT-1, LIM-CNT-6, LIM-CNT-7)
   * GIVEN a user with a maximum of 4 apps and 4 deployed
   * WHEN they deploy another
   * THEN it is refused with the app count error.
   * GIVEN a user under their maximum and an exhausted port pool
   * WHEN they deploy
   * THEN it fails with a port pool error.
1. **Enforced host** (LIM-ENF-1, LIM-ENF-2, LIM-ENF-4, LIM-ENF-9)
   * GIVEN cgroup v2 with the cpu and memory controllers enabled on the account’s slice
   * WHEN an app container starts with 512 MiB and 0.5 CPU
   * THEN the container’s payload cgroup has `memory.max` 512 MiB, `memory.swap.max` 512 MiB and `cpu.max` `50000 100000`, `--cpu-shares=1024` is in the recorded start arguments (no weight was given, so `normal`), and the API reports hard memory, soft memory and CPU as enforced.
1. **No swap accounting** (LIM-ENF-2)
   * GIVEN cgroup v2 with the memory controller enabled on the account’s slice and no `memory.swap.max` on the account’s slice
   * WHEN an app container starts with 512 MiB
   * THEN the cap store holds `memory` and `memory_swap` of 512 MiB, the container starts without `--memory-swap`, a note records that swap is not capped, and the API reports hard memory as enforced.
1. **No recursive protection** (LIM-ENF-3, LIM-ENF-4, LIM-ENF-22, LIM-ENF-28)
   * GIVEN cgroup v2 with the memory controller enabled on the account’s slice and a cgroup2 mount without `memory_recursiveprot`
   * WHEN an app container starts with a 512 MiB hard and 256 MiB soft memory limit
   * THEN the container’s payload cgroup has `memory.max` 512 MiB, `memory.swap.max` 512 MiB and `memory.low` 256 MiB, `MemoryLow` is set on the container’s unit, the account’s slice and `eapodman.slice` (LIM-ENF-22, LIM-ENF-3, LIM-ENF-28), the API reports hard and soft memory as enforced, and there is no warning about soft memory.
1. **Partly enforced host** (LIM-ENF-4, LIM-ENF-4a, LIM-ENF-7, LIM-ENF-8, LIM-ENF-9)
   * GIVEN cgroup v2 with the memory controller enabled on the account’s slice and the cpu controller not
   * WHEN an app container starts with 512 MiB and 0.5 CPU
   * THEN the cap store holds `memory`, `memory_swap` and `cpus`, ea-podman injects only the memory caps and strips the recorded `--cpu-shares` from the create arguments (the recorded file is unchanged), Web Apps is available without acknowledgement, the API reports hard and soft memory as enforced and CPU as not enforced, and the administrator is warned about CPU.
1. **Unenforced host** (LIM-ENF-6, LIM-ENF-8, LIM-ENF-9)
   * GIVEN a cgroup v1 host and no administrator acknowledgement
   * WHEN anyone asks whether Web Apps is available
   * THEN it is unavailable and the API reports hard memory, soft memory and CPU as not enforced.
   * GIVEN the administrator then acknowledges
   * WHEN availability is asked again
   * THEN Web Apps is available, totals and counts are still checked, and the API still reports hard memory, soft memory and CPU as not enforced.
   * GIVEN the acknowledged cgroup v1 host
   * WHEN an app deploys with 512 MiB
   * THEN the pinned `containers.conf` has no `cgroups = "split"` line, the cap store holds the container’s caps and the container is running (LIM-ENF-1, LIM-ENF-4a, LIM-ENF-33). ea-podman passes the stored caps through with the cgroup v1 warning (LIM-ENF-33).
1. **Acknowledgement over time** (LIM-ENF-13, LIM-ENF-14, LIM-ENF-15, LIM-ENF-33)
   * GIVEN a cgroup v1 host where the administrator has acknowledged, and two apps running
   * WHEN the host moves to cgroup v2 with the cpu and memory controllers enabled on the account’s slice
   * THEN the `cgroups = "split"` pin is set, the caps of both apps were already in the cap store, the API reports hard memory, soft memory and CPU as not enforced and not yet taken effect for both apps, and the acknowledgement is ignored.
   * GIVEN one of the two apps is then recreated
   * WHEN availability is checked
   * THEN the API reports hard memory, soft memory and CPU as enforced for that app and still not yet taken effect for the other.
   * GIVEN the host later loses the memory and cpu controllers on the account’s slice
   * WHEN availability is checked
   * THEN Web Apps is available without a new prompt, the API reports hard memory, soft memory and CPU as not enforced, the caps of both apps stay in the cap store but ea-podman injects none of them at the next create, and the `cgroups = "split"` pin is still set (LIM-ENF-33, LIM-ENF-4a).
   * GIVEN the administrator clears the acknowledgement on an unenforced host
   * WHEN availability is checked
   * THEN API calls are refused, and the two running apps keep running.
1. **Controllers enabled after the move to v2** (LIM-ENF-33)
   * GIVEN a host that has moved to cgroup v2 with no controller enabled on the account’s slice, and two apps running with caps in the cap store
   * WHEN the memory and cpu controllers are enabled
   * THEN both containers keep running without the caps, and the API reports hard memory, soft memory and CPU as not enforced and not yet taken effect for both apps.
   * GIVEN one of the two apps is then recreated
   * WHEN the API is asked
   * THEN ea-podman injected its caps, its payload cgroup has them, and the API reports them as enforced for that app and still not yet taken effect for the other.
1. **Caps dropped at create** (LIM-ENF-33, LIM-ENF-1)
   * GIVEN an account slice with the memory controller and no cpu controller, and a record in the cap store with `memory`, `memory_swap` and `cpus`
   * WHEN ea-podman creates the container
   * THEN it injects `memory` and `memory_swap` only, strips the recorded `--cpu-shares` from the create arguments, warns that `cpus` and the weight were dropped, leaves `cpus` in the store, and the container starts.
   * GIVEN an account slice with neither the memory nor the cpu controller, and a record with all caps
   * WHEN ea-podman creates the container
   * THEN it injects no cap and no `--cpu-shares`, warns once for each dropped cap, passes no `--cgroups` flag, and the container starts.
   * GIVEN an account with no account slice, whose `user@<uid>.service` cgroup has the memory controller and no cpu controller, and a record with all caps
   * WHEN ea-podman creates the container
   * THEN it injects `memory` and `memory_swap` only, strips `--cpu-shares` and `-c`, warns that `cpus` and the weight were dropped, and the container starts.
   * GIVEN an account whose slice and `user@<uid>.service` cgroup cannot be read, and a record with all caps
   * WHEN ea-podman creates the container
   * THEN it injects every stored cap with the existing cgroup v1 warning, as before.
1. **Missing caps** (LIM-ENF-32)
   * GIVEN an enforced host and an app with an allocation whose record in the cap store has no `memory` cap
   * WHEN the API is asked about the app
   * THEN it reports hard memory as not enforced and says the cap is missing, and still reports soft memory and CPU as enforced when their caps are present.
1. **No clear the account can reach** (LIM-ENF-34)
   * GIVEN an account that deregisters a container without uninstalling it
   * WHEN the account tries to clear that container’s record in the cap store
   * THEN the clear is refused, and the record is removed only by a root-side removal that uninstalled the container.
1. **Lowered cap before recreate** (LIM-ENF-35)
   * GIVEN a running container whose hard memory cap is lowered and which is not recreated
   * WHEN the account’s totals are checked
   * THEN the lowered figure is charged, and the running container keeps its old cap until it is recreated.
1. **Container with no record** (LIM-ENF-36)
   * GIVEN a container created through ea-podman with no record in the cap store
   * WHEN ea-podman creates it
   * THEN it is created with no caps.
1. **CloudLinux outside the LVE** (LIM-ENF-37)
   * GIVEN a CloudLinux host and an account with a running container
   * WHEN the administrator opens the WHM warnings and the container’s cgroup is read
   * THEN WHM states that Web Apps use is not counted against the account’s LVE limits, and the container is in `eapodman.slice/eapodman-<uid>.slice`, not under `/lve.slice`.
1. **Build container swap** (LIM-RES-21)
   * GIVEN an enforced host
   * WHEN a build container starts
   * THEN it has no `--memory-swap`.
1. **Account-controlled flags** (LIM-ENF-5)
   * GIVEN an account-controlled config containing `--memory=8g`
   * WHEN ea-podman reads it
   * THEN it is rejected.
1. **Recommendations** (LIM-REC-2, LIM-REC-3)
   * GIVEN an adapter recommending 256 MiB and an app set to 128 MiB that otherwise fits
   * WHEN it is deployed
   * THEN the user is warned and the deploy is accepted.
1. **Upgrade backfill** (LIM-RES-25, LIM-RES-26, LIM-RES-27)
   * GIVEN an existing app with no allocation, using 512 MiB
   * WHEN Web Apps is upgraded
   * THEN its Memory is set to 512 MiB, its soft memory to 256 MiB, its CPU to its adapter’s default and `--cpu-shares=1024` (`normal`) in its container’s start arguments, during the upgrade itself, and its memory and CPU caps are in the cap store and its container has been recreated, with the caps applied on an enforced host.
   * GIVEN the same app on a cgroup v1 host
   * WHEN Web Apps is upgraded
   * THEN the caps are written to the cap store, `upgrade --force` recreates the container, ea-podman passes the caps through with the cgroup v1 warning, and it runs with `--cpu-shares=1024` (LIM-RES-25, LIM-ENF-33).
1. **Upgrade into overage** (LIM-RES-16, LIM-RES-28, LIM-RES-29)
   * GIVEN a user whose package allows 10 apps, all deployed at 512 MiB, and the Default memory total of 2048 MiB
   * WHEN Web Apps is upgraded
   * THEN all 10 apps keep running, the API reports a memory overage of 3072 MiB, a new deploy is refused, and the upgrade log counts this user.

### Examples

Concrete values for a user whose effective totals are **2048 MiB hard memory**, **1024 MiB soft memory** and **2.0 CPU** (set on the package), with two apps deployed: app A at 512 MiB hard, 256 MiB soft and 0.5 CPU, app B at 1024 MiB hard, 512 MiB soft and 1.0 CPU. Usage is 1536 MiB hard, 768 MiB soft and 1.5 CPU; remaining is 512 MiB hard, 256 MiB soft and 0.5 CPU. Error identifiers are those in LIM-RES-30.

**Happy path: deploy fits** (LIM-RES-10, LIM-RES-12)

```
input:  deploy { type: "nodejs", memory_mb: 512, soft_memory_mb: 256, cpu: 0.5, cpu_weight: "high" }
output: { status: 1, data: { app: "C", memory_mb: 512, soft_memory_mb: 256, cpu: 0.5, cpu_weight: "high" } }
after:  usage 2048 / 2048 MiB hard, 1024 / 1024 MiB soft, 2.0 / 2.0 CPU, overage { memory_mb: 0, cpu: 0 }
        (the weight is not counted; podman runs with --cpu-shares=2048)
```

**Error case: deploy does not fit** (LIM-RES-10, LIM-RES-24)

```
input:  deploy { type: "nodejs", memory_mb: 768, soft_memory_mb: 256, cpu: 0.5 }
output: { status: 0, error_category: "limit_exceeded", error_limit: "memory_hard",
          detail: "Requested 768 MiB, 512 MiB remaining of 2048 MiB." }
after:  unchanged, usage 1536 MiB, no allocation reserved
```

**Error case: soft memory does not fit** (LIM-RES-3, LIM-RES-24)

```
input:  deploy { type: "nodejs", memory_mb: 512, soft_memory_mb: 384, cpu: 0.5 }
output: { status: 0, error_category: "limit_exceeded", error_limit: "memory_soft",
          detail: "Requested 384 MiB soft, 256 MiB remaining of 1024 MiB." }
after:  unchanged, usage 768 MiB soft, no allocation reserved
```

**Happy path: enforced host** (LIM-ENF-4, LIM-ENF-9)

```
input:  get_available   (cgroup v2, cpu and memory controllers enabled on the account’s slice)
output: { limits_enforced: { memory_hard: true, memory_soft: true, cpu: true },
          memory_mb: { total: 2048, usage: 1536, overage: 0 },
          cpu:       { total: 2.0,  usage: 1.5,  overage: 0 } }
```

**Error case: unenforced host, not acknowledged** (LIM-ENF-8, LIM-ENF-9)

```
input:  deploy { type: "nodejs", memory_mb: 512, cpu: 0.5 }   (cgroup v1, no acknowledgement)
output: { status: 0, error_category: "webapps_unavailable_limits_not_enforced",
          limits_enforced: { memory_hard: false, memory_soft: false, cpu: false } }
after:  nothing deployed; the WHM warning (LIM-ENF-7) links to the documentation page (LIM-ENF-10)
```

### Constraints

* A resource’s limits are enforced only on cgroup v2 with its controller (memory or cpu) enabled on the account’s slice (LIM-ENF-4). Web Apps containers are rootless, and rootless podman ignores limits on cgroup v1.
* An account’s containers, anchor and builds run in `eapodman-<uid>.slice`, and only root sets its properties (LIM-ENF-18, LIM-ENF-19).
* Usage is the sum of configured per-app settings, never measured consumption (LIM-RES-9).
* Every app has a CPU setting, a CPU weight and a Memory setting. There is no fallback for one without (LIM-RES-8).
* CPU has a hard limit and a weight. Memory has hard and soft. The API accepts one of five fixed weights, a user may set any other value in their own `ea-podman.json`, and a weight is not counted against a total and ranks only a user’s own apps and their build container (LIM-RES-19, LIM-RES-35, LIM-RES-37, LIM-RES-41). Every limit value is positive and a soft memory limit never exceeds its hard limit (LIM-RES-17, LIM-RES-18).
* Users cannot change their totals or app count maximum (LIM-1). Build container caps are fixed (LIM-RES-21), and a user runs at most one build at a time (LIM-RES-32).
* The [API](#api) has no [App Type](#app-types) specific logic, so limits cannot differ by App Type (LIM-3).
* App count exists only because the port pool is shared by every account on the server (LIM-CNT-7).
* Errors are machine-readable with stable identifiers (see [Errors](#errors) and LIM-RES-24).
* The acknowledgement setting lives in `cpanel-plugin-common`, so the Web Apps plugin must require a version that defines it (LIM-ENF-11, LIM-ENF-12).
* Overage is never stored, only derived (LIM-RES-22).
* Limit checks and reservations run under the user’s registry lock (LIM-RES-34), which stage holds for up to 300 seconds, so a user’s own concurrent requests can wait that long.
* Limits bind only what Web Apps does on a user’s behalf, per the Note at the top of this section.

### Out of scope

* Pids limiting.
* General account disk space and database limits (owned outside this plugin).
* WHM controls for setting limits (CPANEL-56151). The WHM warning (LIM-ENF-7) and the acknowledgement Tweak Setting (LIM-ENF-11) are not such controls: they set no limit value and are not a WHM page for managing limits, so they are in scope here and are not the “WHM UI” item under [Out of scope for July 2026 release](#out-of-scope-for-july-2026-release).
* A soft CPU total, a way to set a granular share value through the API, or administrator-set share values. The API accepts one of five fixed weights and a weight is not counted (LIM-RES-19, LIM-RES-35, LIM-RES-37). A user can set any value in their own `ea-podman.json` (LIM-RES-41).
* Protecting one account’s CPU from another’s. A weight only ranks a user’s own apps.
* Limits on containers a user runs directly from the shell, outside Web Apps (see the Note above).
* CloudLinux LVE account-wide limits. It is not a Web Apps limit; it is mentioned in the WHM warning (LIM-ENF-37) and the public documentation page (LIM-ENF-10). Web Apps processes stay outside the LVE (LIM-ENF-37).
* Rootful containers.
* Stopping or throttling running apps when a total is lowered (LIM-RES-15).
* Limits that vary by [App Type](#app-types) (LIM-3).

## Domains

An app can be deployed to any of three locations:

* `<SLUG>.<DOMAIN>` — a subdomain whose label is the app’s [slug](#general-flow). **Preferred/default.**
* `<DOMAIN>/<URI>` — a subdirectory of an existing domain. (Will be later CPANEL-54663)
* `<DOMAIN>` — the root of an existing domain. (Will be later CPANEL-54662)

In every case the target must be free to be used by the app:

* **If the location is not already a Web Apps app** it may have existing content (e.g. the document root or subdirectory already serves something), so we **warn** that deploying the app will take over that location and any content there.
* **If the location is already a Web Apps app**, it is **unavailable** — another app can’t be deployed over it.

For anything other than a fresh `<SLUG>.<DOMAIN>`, that warning is paired with an **“I understand” checkbox**, surfaced as an explicit API parameter the caller must set to confirm it’s OK to use the existing location. The [API](#api) refuses the deploy unless that parameter is present.

There’s also existing custom config to consider: on a domain already in use, other config (rewrites, handlers, etc.) may take precedence and result in the app not being served. That’s another reason a fresh, unused `<SLUG>.<DOMAIN>` is the ideal target.

A new subdomain gets SSL the usual way and time frame. The open question is **SSL timing**: a user shouldn’t create an app, open its URL, and get a certificate error while AutoSSL catches up — a cert needs to be in place before the app is presented as ready. A **temporary domain** is also an option (works out of the box) and an acceptable fallback if prompt SSL proves too difficult for the initial release.

## Images

Apps run from container images, and the [Adapters](#adapters) declare which images/tags each [App Type](#app-types) supports.

**The plan for the initial release is to pull those images directly from Docker Hub** — the standard registry, no extra infrastructure. Recording it here so it’s an explicit decision.

A mirror is a possible future enhancement, not a requirement. These are things we could do now, later, or never:

* **Helping users help themselves** is an easy win that would buy us time — and it’s basically documentation (maybe a script or two, but probably not). That covers setting up Docker Hub credentials (e.g. for higher pull rate limits), other setting optimizations, and configuring their own mirror.
* **A WebPros-hosted mirror** doesn’t require new infrastructure. It should be a matter of grabbing the images we need, building the metadata, and publishing on httpupdate — just a scheduled pipeline script.

## Databases

Databases are **out of scope for the July 2026 release** (the DB wizard is a fast follow, so there’s time to settle the details). When we do build it, the principles are:

* The app’s [slug](#general-flow) is king — if we create a database, we name it from the slug.
* Most likely we use the existing cPanel database API and follow the database limits it already imposes.
* The app and its database must be tied together so neither gets orphaned.

## Errors

The [API](#api) must return **machine-readable errors** — structured output with stable error identifiers plus human-readable detail, not just free-form text — so a consumer such as an [MCP](#mcp) can reliably detect what went wrong and self-correct (e.g. a limit was hit, or a build failed for a specific reason) without scraping prose.

## Misc

### General Flow

1. Install (`ea-podman install …`)
   1. get a zip file or git repo
   2. detect which [App Type](#app-types) it is, using [Adapters](#adapters)
   3. configure it based on [Adapters](#adapters) and input
   4. deploy it to a subdomain
2. Lifecycle management
   1. Config updating
   2. Service state/control
   3. Update [app code](#updating-an-app) (git: `git pull`) and/or container (`ea-podman upgrade …`)
3. Uninstall (`ea-podman uninstall …`)
   * Should cleanup subdomain and web server config and anything else outside of ea-podman.

Each app should have a slug, either given or derived from the zip or git name. That slug is used in the podman name (pod name and directory), the subdomain, and anywhere else we need to refer to it. Because the slug must be a valid subdomain label, its format is constrained to lowercase alphanumerics and hyphens — which also makes it path-safe for use in directory names.

Each app will log to `~/logs/webapps/SLUG.log`. `podman` can do this (and rotate them in real time) using the example flags in [the podman wiki article](https://webpros.atlassian.net/wiki/spaces/ZC/pages/6692208704/AI+friendly+Web+Apps+Technical#podman).

### Updating an App

Two things can be updated independently: the **container/image** and the **app code**.

- **Container/image** updates apply to any app regardless of source, via `ea-podman upgrade …`.
- **App code** updates depend on how the app was deployed.

**Git-deployed apps** have a first-class re-deploy path: `git pull` then deploy, with `.gitignore` expressing which paths (uploads, generated files, runtime config, etc.) are preserved across re-deploys. This is the recommended path for any app under ongoing development.

**Zip-deployed apps** have no such path, and we deliberately do not invent one. A zip is a one-shot snapshot: it carries no pull source and no manifest of what is precious. A running app may also have accreted runtime state the original zip never knew about — a [database](#databases), uploaded media, generated config — and an app that started static may no longer be. So we never merge a new zip into a running app (neither "unzip on top" nor "wipe and unzip with smart logic"), because guessing what to preserve is re-inventing a fragile, partial git.

Instead, a zip-deployed app has two explicit, opt-in update options:

1. **Convert to git.** The user attaches the app to a git remote, after which it becomes a git-deployed app and inherits the full re-deploy lifecycle above (including `.gitignore`). This is the recommended path once an app needs ongoing updates. Conversion is a one-time migration, not new lifecycle machinery — it moves the app onto the path we already support rather than building a second one.
2. **Replace from a new zip (full redo).** The app's code/app directory and container are wiped and rebuilt from the new zip. Because this discards anything not in the new zip, it is gated behind an explicit acknowledgement — not free-form text but a deterministic flag/field, so an [MCP](#mcp)/[API](#api) consumer opts in unambiguously and can never trigger a wipe by accident. A tied [database](#databases) is preserved by default; removing it is a separate, explicit action so neither the app nor its data is silently orphaned.

### Streaming Output

Long-running [API](#api) actions (build, deploy, etc.) and app logs need to stream output to the caller so an [MCP](#mcp) can follow progress and debug problems. The live experience for [UIs](#ui) is part of the UI epic; for the [API](#api) we should be able to stream via the existing generic SSE API (run a command, then tail its output), with a web-app-specific endpoint as an option if that proves insufficient.

### `ea-podman`

Other things were evaluated and are problematic for one reason or another.

See https://webpros.atlassian.net/wiki/spaces/ZC/pages/6692208704/AI+friendly+Web+Apps+Technical#podman for the benefits of this approach.

### Adapters

An “adapter” is what will contain all data and logic about languages and their frameworks that we need to inform the [API](#api) so that it can operate on an app of a given language/framework.

The exact structure will materialize as the feature progresses.

They will definitely include:

1. What images/tags we support
2. What default CPU and memory limits should be
3. Detection logic
4. Determining exact commands to run for the task at hand, like build and start

**They must be separate from [API](#api) code/files**.

So separate that they could be managed in their own package without needing to update the [API](#api). Doing them in a separate package, while not required, would make that separation clearer, easier to preserve, and facilitate more rapid maintenance like any upstream-based EA4 pkg (after initial release the [API](#api) will rarely update but the adapters will regularly change). If we want to do that initially or sometime later we will use `ea-webapp`.

**They must be extendable by 3rd parties and admins**.

This is very simple, see https://webpros.atlassian.net/wiki/spaces/ZC/pages/6691619038/Settings+Config#3rdparty for more)

### Out of scope for July 2026 release

- WHM UI
- Jupiter UI
- dormant behavior (podman’s pause/unpause)
- staging apps
- Backup hooks/transfers
- Mass upgrade management for admin or user (there is `ea-podman upgrade --all`)
- Private git repo SSH key management (phase 2 — not July). Initial release supports public repos (and zip uploads); secure storage/handling of deploy keys for private repos comes later.
- Databases (see [Databases](#databases)) — DB wizard is a fast follow
- Application Manager deprecation or app migration:
