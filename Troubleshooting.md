# Troubleshooting Valheim Game Server CI/CD

> This page documents common errors when setting up the Valheim Docker server with GitHub Actions, Deploy Keys, and a self-hosted runner.

## SSH & GitHub Authentication Issues

> **Error:** `Permission denied (publickey)`

*   **Cause:** GitHub isn’t accepting the SSH key your server offered.
*   **Fix:**
    1.  Generate a new ED25519 keypair:
        ```bash
        ssh-keygen -t ed25519 -C "valheim-repo-deploy" -f ~/.ssh/id_ed25519_valheim -N ""
        ```
    2.  Add the public key (`.pub`) as a Deploy Key in your repo:
        → `Settings` → `Deploy Keys` → `Add deploy key`.

        Paste the entire single line starting with `ssh-ed25519`....
    3.  Force Git to use it:
        ```bash
        cat > ~/.ssh/config <<'EOF'
        Host github.com
          HostName github.com
          User git
          IdentityFile /home/game_server/.ssh/id_ed25519_valheim
          IdentitiesOnly yes
        EOF
        chmod 600 ~/.ssh/config
        ```
    4.  Test:
        ```bash
        ssh -T git@github.com
        ```
        Expected:
        ```text
        Hi <user>! You've successfully authenticated, but GitHub does not provide shell access.
        ```

## Docker Permission Issues

> **Error:** `permission denied while trying to connect to the Docker daemon socket`

*   **Cause:** The runner user (`game_server`) isn’t in the `docker` group.
*   **Fix:**
    ```bash
    sudo groupadd --system docker 2>/dev/null || true
    sudo usermod -aG docker game_server
    sudo systemctl restart docker
    sudo chgrp docker /var/run/docker.sock
    sudo chmod 660 /var/run/docker.sock
    ```
*   Log out & back in (or restart the runner service).
*   **Verify:**
    ```bash
    id game_server        # should list 'docker'
    docker ps             # should work without sudo
    ```

## Runner Service Issues

> **Error:** `unit docker.service could not be found`

*   **Cause:** Docker wasn’t installed via system packages or the service name differs.
*   **Fix** (recommended official Docker install):
    ```bash
    sudo apt update
    sudo apt install -y ca-certificates curl gnupg lsb-release
    curl -fsSL <https://download.docker.com/linux/ubuntu/gpg> | \\
      sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \\
    <https://download.docker.com/linux/ubuntu> $(lsb_release -cs) stable" | \\
    sudo tee /etc/apt/sources.list.d/docker.list
    sudo apt update
    sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
    sudo systemctl enable --now docker
    ```

## GitHub Runner Not Deploying

> **Error:** `Workflow runs but doesn’t restart containers`

*   **Cause:** The runner doesn’t have Docker access or the deploy script isn’t executable.
*   **Fix:**
    ```bash
    chmod 750 /home/game_server/bin/deploy_valheim.sh
    chown game_server:game_server /home/game_server/bin/deploy_valheim.sh
    ```
*   Add diagnostic step to workflow:
    ```yaml
    - name: Runner diagnostics
      run: |
        whoami
        id
        docker ps
    ```

## Common Git Config Problems

> **Error:** `no such identity: ~/.ssh/id_rsa`

*   **Cause:** Git was forced to use the wrong identity.
*   **Fix:**
    ```bash
    git config --global --unset core.sshCommand
    git -C /home/game_server/gameserver config --unset core.sshCommand
    ```
*   Ensure only `id_ed25519_valheim` is used via `~/.ssh/config`.

## General Debugging Commands

When stuck, these commands are your friends:
```bash
# Runner service status
systemctl status $(systemctl list-units --type=service | grep runner | awk '{print $1}')

# See which user is running the runner
ps -o user,group,cmd -C Runner.Listener

# Docker socket permissions
ls -l /var/run/docker.sock

# Current groups for game_server
id game_server
