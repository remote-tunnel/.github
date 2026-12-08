<h3 align="center">remote-tunnel</h3>

<p align="center">
  Open a folder on a Linux or macOS machine, or a Kubernetes pod, from your editor,<br>
  through a tunnel server you host yourself.
</p>

---

**remote-tunnel** is a self-hosted tunnel for remote development. A small agent runs next to
the code and connects out to your server; your editor connects to the same server and opens a
remote window on the agent's machine. Nothing on that machine listens for inbound
connections, so it works behind NAT, on bare metal and inside pods.

```text
editor + extension ──▶ tunnel-server ◀── tunnel-agent ──▶ VS Code Server
                       (your server)     (laptop, VM, bare metal or pod)
```

| Repository | What it is |
|---|---|
| [remote-tunnel](https://github.com/remote-tunnel/remote-tunnel) | `tunnel-server` and `tunnel-agent`, in Go |
| [vscode-remote-tunnel](https://github.com/remote-tunnel/vscode-remote-tunnel) | The editor extension |

- **Self-hosted:** your own server and access tokens; no third-party account involved.
- **End-to-end encrypted:** the server only relays bytes between editor and agent.
- **Compatible:** speaks the Dev Tunnels relay protocol and the VS Code CLI control
  protocol, and is tested against Microsoft's open-source SDKs.

> Early and experimental. Not affiliated with or endorsed by Microsoft.
