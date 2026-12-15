# Memory stalls on the agent workstation

*From the lab's incident notes and change logs, 2026-10-17 to 2026-12-09.*

The agent workstation is an unprivileged LXC container on the Proxmox host. The Claude Science server runs there as a
systemd service, and every login (ssh, VS Code Server, Claude Code) runs in systemd's `user.slice`. AI agent sessions
(the Claude Science app, later Claude Code) took the measurements and made the changes; I approved each change.

## Problem

Four times the container became unusable while the server reported itself healthy:

| date | measured |
|---|---|
| 10-17 | the app never finished loading; server 10.7 GiB; 0.50 GB of page cache for a 2.31 GB database |
| 10-19 | ssh timed out; container 16,290 of 16,384 MiB, no swap; I/O pressure 99 % |
| 12-04 | ssh timed out; `user.slice` 6,143 of its 6,144 MiB cap; I/O pressure 98.6 % |
| 12-09 | ssh hung; `user.slice` 6,143 of 6,144 MiB; I/O pressure 99 %; the server itself fine |

## What was found

- The server's heap grows with use and is not given back: 160 and 293 MiB an hour in October, and all 20 runs sampled
  since 10-17 grew until restarted. Anthropic's documentation had no memory guidance when checked on 10-17, so the
  mitigations are the lab's own.
- 10-17: the service's own `MemoryHigh=11G` throttle squeezed the database out of page cache.
- 10-19: the server's 12 GiB cap held; the pressure moved to 23 uncapped VS Code Server processes.
- The mechanism, named on 12-04 from the cgroup counters: a memory-capped group without swap reaches its limit, and the
  kernel keeps evicting and re-reading its file pages instead of killing anything. About 0.5 GB/s of reads saturate
  the one RAID volume the host and every guest share. `user.slice` hit its limit 3,774,599 times from 10-24 to 12-04,
  with 0 OOM kills: the cap meant to protect the logins starved them.
- Agent tooling was part of the load: on 12-09 Claude Code held 3,202 MiB in 20 processes.
- Health checks passed all through the October stalls; I/O pressure and ssh reachability showed the fault.

## What changed

- **10-17:** a graceful restart; `MemoryHigh` lifted and `MemoryMax=12G` kept as the backstop; a 15-minute memory
  sampler.
- **10-19:** VS Code Server stopped from the Proxmox host; `user.slice` capped at 3 GiB, no swap.
- **10-20:** container 16 to 24 GiB; `user.slice` 3 to 6 GiB (the 3 GiB cap had caused 47 OOM kills).
- **12-08:** systemd-oomd installed as a dry run: end a login session after 30 s at 30 % memory pressure in
  `user.slice`. Approvals no longer go through VS Code on this container.
- **12-09:** an "unstick" command that reaches the container through the Proxmox host when ssh hangs, and by default
  stops only VS Code Server; `user.slice` raised from 6 to 9 GiB.

## Result

- Each stop ended its stall within minutes: I/O pressure 99 to 3.7 % (10-19) and 98.6 to 0.3 % (12-04); on 12-09 the
  group fell from 6,143 to 4,504 MiB and ssh answered in 0.40 s.
- The server's cap now ends in clean kills instead of stalls: 5 OOM kills from 10-27 to 11-16, each restarted by
  systemd.

## Lessons

- A memory cap without swap can starve the processes it protects instead of killing anything. Watch memory and I/O
  pressure, not only "healthy" checks.
- Keep interactive logins apart from the work that fills memory, or give them a reservation (not done here yet).
- Make the way back in independent of the thing that breaks: the unstick command needs the host, not ssh.
