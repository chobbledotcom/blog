---
title: Hardening NixOS - Updated December 2026
description: How I run coding agents, manage secrets, decide what survives a reboot and keep an eye on what starts up on my NixOS machines.
date: 2026-12-27
tags:
  - nixos
redirect_from:
  - /blog/24-11-28-hardening-nixos/
---

I wrote a post back in 2024 when I was still getting to grips with NixOS, covering some of the steps I'd taken to harden it. My config has evolved and grown tonnes since then, and because I'm now using LLMs more regularly for code generation (and for maintaining my Nix config) I thought a more sensible post could be to instead collate a bunch of "hardening" type things from my NixOS config and to share them here with brief explanations and links to more info, so that you can decide whether or not these fit your workflows.

On re-reading my old post I noticed I'd included `homeMode = "0777"` in the example config, which gave every other user on the machine permission to write to my home directory.

I use the same flake for six machines now, including the Chobble web server, my two laptops and `stef`, my build machine and gaming PC.

## Giving a coding agent a copy of my work

If I download somebody else's code and ask an LLM to work out why the tests are failing, the first thing it's likely to do is run them. So I've given whoever wrote the tests the same access to my computer that I've got, even if the LLM does exactly what I've asked it to do.

I've recently been working on a script called `omp-vm` which uses the [agent-vm flake](https://github.com/nix-gizmos/agent-vm) to run my coding agent in a little NixOS virtual machine. It makes a copy of whichever directory I'm in (`$WS` below) for the agent to work on:

```sh
WORK_DIR="$WS" \
AGENT_HOME_MODE=ephemeral \
WORKSPACE_GUARD=1 \
CRI_STORAGE_SIZE=0 \
EGRESS_POLICY=enforce \
EGRESS_BUILTIN=1 \
EGRESS_ENDPOINTS="$RUN/endpoints.json" \
EGRESS_ALLOW="$egress_allow" \
```

The script takes a snapshot of the directory before it starts the agent, so even if I've got a load of half-finished work I haven't committed yet, I can see just the changes the agent made and pick which files to copy back.

The VM can talk to a list of destinations. For Neuralwatt and OpenCode Zen a proxy on the host adds the API keys to permitted requests. The agent can use those accounts without being given the keys.

For a repo I don't trust I use `omp-vm --untrusted`. This skips a step where I get [devenv](https://github.com/cachix/devenv) to set up the project's development environment on my own machine, and leaves out my GitHub, Kagi and Codex credentials.

It's worth bearing in mind that I'm copying the whole working directory, including files I've told Git to ignore. If there's a `.env` file in there the agent can read it.

## Giving an agent access to Linear and Figma

Sometimes I just want the agent on my desktop to read a Linear issue or look at a Figma design. I have a little extension, installed by [Home Manager](https://github.com/nix-community/home-manager), which offers a handful of specific read operations. I get this choice per service:

```js
["Deny", "Allow once", "Allow for this session"]
```

The extension picks the API address, reads the token after approval and refuses redirects. I can type `/revoke-reads` to withdraw permission. Those tools aren't available to subagents or in the VM.

I've also put a wrapper around GitHub's `gh` command to stop the agent doing things like starting GitHub Actions workflows or merging its own pull request when I've given the VM access to a particular repo. That only helps if the agent uses my wrapper.

## Keeping secrets out of Git and the Nix store

At the end of the 2024 post I'd said I needed to get round to using a secret manager. I went with [sops-nix](https://github.com/Mic92/sops-nix) and [age](https://github.com/FiloSottile/age), which let me keep encrypted YAML files in Git and specify which computers can decrypt each one. So for example the Chobble server doesn't need to be able to decrypt the file containing my laptop login password hash.

Each machine has its own age key which only root can read. When I rebuild, sops-nix decrypts the individual secrets I've asked it for and I can set the owner and permissions on each one.

For instance, this is how I set the login password on both laptops without putting even the hash in the Nix store:

```nix
users.mutableUsers = false;
sops.secrets.laptop_password_hash = {
  neededForUsers = true;
  sopsFile = ../../secrets/desktops.yaml;
};
users.users.user.hashedPasswordFile = config.sops.secrets.laptop_password_hash.path;
```

The fiddly bit is `neededForUsers`: the hash has to be available **before** NixOS creates the users. With [`mutableUsers` off](https://search.nixos.org/options?query=users.mutableUsers), changing it with `passwd` won't stick across rebuilds.

One less obvious secret is my default search engine URL, which contains a Kagi token. Putting that URL in [Chromium's NixOS policy](https://search.nixos.org/options?query=programs.chromium.extraOpts) would make it readable by other users of the machine. Instead a service builds the policy at boot:

```sh
install -m 0400 -o user -g users "$tmp" "$dir/kagi-search.json"
```

In LibreWolf I put a dummy value in the Nix store and replace it in the local profile during activation. Neither trick hides the token from software running as me, which is another reason for the VM.

## Three uses for one YubiKey

On my Framework laptop I use a FIDO2 SSH key for logging into other machines and signing Git commits. The file `~/.ssh/id_ed25519_sk` is a handle. Copying it to another machine doesn't give you the ability to sign things without the YubiKey.

GNOME's SSH agent kept telling me `agent refused operation`. The fix was to [turn off just that agent](https://search.nixos.org/options?query=services.gnome.gcr-ssh-agent) and [use OpenSSH's](https://search.nixos.org/options?query=programs.ssh.startAgent), leaving GNOME Keyring alone:

```nix
services.gnome.gcr-ssh-agent.enable = false;
programs.ssh.startAgent = true;
```

My Git signing wrapper pops up a little "Touch YubiKey" notification. For SSH I use `ControlMaster = "auto";` and `ControlPersist = "10m";` so a script making five connections can reuse the first one. That's also ten minutes after the last client disconnects during which another connection can reuse it without a touch.

The third use is editing SOPS files. [age-plugin-yubikey](https://github.com/str4d/age-plugin-yubikey) uses the key's PIV smart card functionality via [pcscd](https://search.nixos.org/options?query=services.pcscd.enable). I can put the non-secret identity stub in Home Manager and use a PIN and a touch to decrypt files encrypted to that key. It doesn't need to be plugged in for a machine to boot.

## OpenSSH over Tailscale

In 2024 I was fiddling about with iptables rules containing my home IP address. Now my desktop and development machines use ordinary [OpenSSH](https://search.nixos.org/options?query=services.openssh.settings) over [Tailscale](https://search.nixos.org/options?query=services.tailscale.enable). Tailscale gets me to the machine, then OpenSSH checks my key.

```nix
openFirewall = false;
authorizedKeysInHomedir = false;
```

That second [OpenSSH option](https://search.nixos.org/options?query=services.openssh.authorizedKeysInHomedir) is my favourite. If someone gets a shell as me, appending their key to `~/.ssh/authorized_keys` won't let them back in. I declare the keys in Nix instead. I also disable password and keyboard-interactive logins, root login, agent forwarding and X11 forwarding. The Chobble server has separate SSH config as Forgejo manages its own keys.

I allow port 22 on `tailscale0`. In fact I [trust that whole interface](https://search.nixos.org/options?query=networking.firewall.trustedInterfaces), so the tailnet's access rules matter for a lot more than SSH. I've got a little script which sends me an [ntfy](https://ntfy.sh/) message when somebody logs in over SSH. It remembers which connections it's already told me about as otherwise I'd get a notification every time I opened a new tmux pane.

I also keep [sudo's password cache](https://search.nixos.org/options?query=security.sudo.extraConfig) separate per terminal. Running `sudo` in one terminal shouldn't authorise an agent in another:

```nix
security.sudo.extraConfig = ''
  Defaults timestamp_timeout=10
  Defaults timestamp_type=tty
'';
```

## What survives a reboot?

On my Framework and Dell Latitude laptops the root filesystem is a `tmpfs`. Here's the [root mount](https://search.nixos.org/options?query=fileSystems) on the Framework:

```nix
fileSystems."/" = {
  device = "tmpfs";
  fsType = "tmpfs";
  options = [ "defaults" "size=8G" "mode=755" "noexec" "nosuid" "nodev" ];
};
```

This means I start with an empty root filesystem every time I boot. I mount [encrypted storage](https://search.nixos.org/options?query=boot.initrd.luks.devices) at `/persistent`, bind mount `/persistent/nix` at `/nix` and use the [impermanence flake](https://github.com/nix-community/impermanence) to keep a list of what else I want to survive - my SSH host keys, NetworkManager connections, documents, saved games etc.

I used to persist `~/.config/autostart` because I wanted Nextcloud to start when I logged in. Now I declare that one autostart entry in Nix. There's no reason to keep *anything else* a program happens to put in there.

A reboot won't undo a change to a repo or a browser profile I've chosen to keep. And it's very easy to lose something you meant to keep. I'd sort out backups first.

### Swap, fingerprints and unlocking things

- `tmpfs` can use swap. On the Framework and `stef` I set [`randomEncryption.enable = true;`](https://search.nixos.org/options?query=randomEncryption) on the swap device. I get a new key each time I boot, which rules out resuming from hibernation, so I've disabled that too.
- When I [log in with my fingerprint](https://search.nixos.org/options?query=services.fprintd.enable) on the Framework, GNOME hasn't got a password to unlock my keyring with. I use [`tpm-keyring-unlock`](https://github.com/mtriam/tpm-keyring-unlock) and [`security.tpm2.enable = true;`](https://search.nixos.org/options?query=security.tpm2.enable) to store the keyring password encrypted with the laptop's TPM.
- If I reboot `stef` while I'm working on a laptop I can unlock its disk remotely. There's a separate [SSH server in the initrd](https://search.nixos.org/options?query=boot.initrd.network.ssh) which starts before Tailscale is running. I restrict the keys with `command="systemctl default"` and give it its own host key because the initrd lives on the unencrypted boot partition.

## Where should programs be allowed to run from?

I mount `/tmp` and `/dev/shm` with `noexec,nosuid,nodev` on all six machines. I use a [systemd mount](https://search.nixos.org/options?query=systemd.mounts) for `/tmp` so I can add `noexec` to the usual tmpfs options. Some of the things I build on `stef` need a fair bit of temporary space so I keep `/tmp` on disk there, with the same restrictions on a bind mount.

On the laptops I generate a drop-in for each persisted directory's mount unit, unless it's on a list of exceptions like `~/git` and Steam:

```ini
[Mount]
Options=
Options=bind,x-gvfs-hide,noexec,nosuid,nodev
```

So `~/Downloads` survives a reboot but I can't run a binary directly from there. I can still ask Bash to read a shell script there. `noexec` isn't a sandbox.

This broke `devenv`, which writes a temporary script and then runs it. I've wrapped `devenv` so it uses `$XDG_RUNTIME_DIR/devenv-tmp` for its temporary files and I can leave `/tmp` alone.

### Restricting individual services

For services like Caddy I can be much more specific with [systemd's service settings](https://search.nixos.org/options?query=systemd.services.%3Cname%3E.serviceConfig):

```nix
storeExecOnly = {
  NoExecPaths = [ "/" ];
  ExecPaths = [ builtins.storeDir ];
};

wxService = storeExecOnly // {
  MemoryDenyWriteExecute = true;
};
```

Caddy can serve a file somebody's uploaded without being able to execute it directly. The last setting [restricts writable executable memory](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#MemoryDenyWriteExecute=), which causes problems for just-in-time compilers. SilverBullet runs on Deno so it gets the path restrictions only. Forgejo needs to run Git hooks from repositories so I leave it out of both.

I also set a few [kernel sysctls](https://search.nixos.org/options?query=boot.kernel.sysctl) to restrict which processes can debug each other and what unprivileged users can learn about the kernel:

```nix
boot.kernel.sysctl = {
  "kernel.yama.ptrace_scope" = 1;
  "kernel.kptr_restrict" = 2;
  "kernel.dmesg_restrict" = 1;
  "fs.protected_hardlinks" = 1;
  "fs.protected_symlinks" = 1;
  "fs.protected_fifos" = 2;
  "fs.protected_regular" = 2;
};
```

The last four limit some nasty surprises involving other people's files in shared directories. The kernel docs explain [the filesystem settings](https://docs.kernel.org/admin-guide/sysctl/fs.html) and [Yama's ptrace restrictions](https://docs.kernel.org/admin-guide/LSM/Yama.html).

## Spotting things that start themselves

One handy consequence of using Home Manager is that I know what most of my startup files should look like. They're symlinks into `/nix/store`.

Five minutes after boot and then hourly, a [systemd timer](https://search.nixos.org/options?query=systemd.timers) runs a script which checks these directories:

```sh
dirs=(
  "$AUDIT_HOME/.config/systemd/user"
  "$AUDIT_HOME/.config/autostart"
  "$AUDIT_HOME/.config/containers/systemd"
)
```

Apart from a few explicit exceptions, a regular file, a broken symlink or a link resolving outside the store triggers an ntfy message. I hash the list of findings so I don't get the same message every hour. It won't stop anything starting, or tell me whether a program in the store is trustworthy. It tells me when something's installed itself differently to how I'd have installed it.

## Building NixOS for my laptops on `stef`

One thing I got fed up of was waiting for each of my computers to compile the same bit of software. `sops-install-secrets` was one I kept having to build, for example.

Now I can run `update-system --via-stef` on a laptop. My script updates `flake.lock` on the laptop, copies my config over to `stef` and builds the laptop's new system there. The laptop downloads the result from a [Nix binary cache](https://search.nixos.org/options?query=services.ncps) I run on my media centre using [ncps](https://github.com/kalbasit/ncps).

I've recently changed this so uploads go over HTTPS and need a password, even from inside my network. Downloads don't need a password. Only `stef` has the extra third-party caches configured, although of course I'm still trusting whatever `stef` downloaded when I install it on my laptop.

The Chobble server doesn't use my home cache. I wanted to be able to copy a build straight to it over SSH without adding my everyday account to Nix's [`trusted-users`](https://search.nixos.org/options?query=nix.settings.trusted-users), which would effectively give it root access. So my `update-host` script signs the build and its dependencies with a key only root can read:

```sh
sudo nix store sign -r --key-file "$key" "$topology"
nix copy --to "ssh-ng://$host" "$topology"
```

The receiving machine [trusts the public key](https://search.nixos.org/options?query=nix.settings.trusted-public-keys). Switching to the new system still needs `sudo` on that machine.

## Limiting what my scripts can do

I also use `stef` for running LLMs locally. Once I've downloaded a model I can run the tuning software with no internet access and give it a read-only copy of the model. These are the options I pass to [Podman](https://search.nixos.org/options?query=virtualisation.podman.enable):

```sh
podman run --rm --init --network=none --cap-drop=all \
  --security-opt=no-new-privileges \
  --volume "$model:/model.rad:ro" \
  --volume "$home_dir:/radiance-home:rw" \
```

I've done something similar with the [systemd service](https://search.nixos.org/options?query=systemd.services.%3Cname%3E.serviceConfig) which syncs my notes with Nextcloud. It gets its WebDAV password via `LoadCredential` and apart from its own state directory it only needs to write to the folder containing my notes:

```nix
NoNewPrivileges = true;
PrivateTmp = true;
ProtectSystem = "strict";
ReadWritePaths = [ "${folder.localPath}" ];
```

Of course it's quite capable of deleting all my notes *inside* that folder. So I take a local copy before each two-way sync and copy both sides before a full resync.

## Putting a login in front of web apps

On the Chobble server I use [Caddy](https://search.nixos.org/options?query=services.caddy.virtualHosts) and [Authelia](https://search.nixos.org/options?query=services.authelia.instances) to put a login in front of web apps. I've made `auth_type = "forward_auth";` the default in my reverse proxy module, so if I forget to specify who should have access to a new app, Caddy checks with Authelia before it lets anybody in. I have to explicitly set `auth_type = "none";` to skip that check.

For HTTPS between my own computers I've got my own certificate authority. I add its public certificate to each machine's [list of trusted certificates](https://search.nixos.org/options?query=security.pki.certificateFiles):

```nix
security.pki.certificateFiles = [ ../../certs/root.crt ];
```

The downside of the way I've done this is that my Caddy instances share the signing key via SOPS. If somebody gets hold of that key on any one machine they can issue certificates all the others will trust.

## What happens if the VPN disconnects?

I want some of the software on my media centre to lose its internet connection altogether if it can't get online via a [Tailscale exit node](https://tailscale.com/kb/1103/exit-nodes). I've got a [container](https://search.nixos.org/options?query=virtualisation.oci-containers) running Tailscale and the other containers which need to use the VPN share its network namespace, so one set of firewall rules applies to the lot of them.

After allowing loopback, replies and Tailscale's own control traffic, the last two IPv4 rules are:

```sh
iptables -w -A OUTPUT -o tailscale0 -j ACCEPT
iptables -w -A OUTPUT -j REJECT
```

I mirror the rules for IPv6 where available. The detail I'd be most likely to forget is DNS. If the apps ask the host to look things up, the host can send those requests outside the tunnel. So the apps use public resolvers reached through the same tunnel.

## Updating the firmware on my graphics card

ASUS supply the firmware for my graphics card as a Windows executable. I've got a script which checks the SHA-256 of the downloaded zip file and extracts just the ROM I want from the .exe without running it. It then asks [fwupd](https://search.nixos.org/options?query=services.fwupd.enable) about the card:

```python
if not {"updatable", "signed-payload"} <= set(device.get("Flags", [])):
    raise ValueError("fwupd does not expose a signed firmware update path for this card")
```

If I run `r9700-vbios-update` it'll tell me which version I've got and which version I've downloaded. To flash the card I have to run it again with `--apply` and type in the build number, at which point it checks again that it's still looking at the same card with the same firmware on it.
