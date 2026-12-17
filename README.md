# claude-skills

Claude Code skills, backed up with personal and machine details removed.

## lab-server

Connect from WSL to a Windows lab server over OpenSSH: passwordless login, running cmd/PowerShell commands remotely, moving files with scp/tar, keeping long jobs alive after the client disconnects, and troubleshooting (proxy TUN interception, key permissions, password fallback).

Install:

```sh
cp -r lab-server ~/.claude/skills/
```

Then replace the `<PLACEHOLDER>` values in `lab-server/SKILL.md` with your own, and add the host to `~/.ssh/config`:

```
Host dev
    HostName <SERVER_IP>
    User <USER>
    IdentityFile ~/.ssh/id_ed25519
```
