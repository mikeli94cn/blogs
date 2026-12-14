To allow your coding agent to push to a remote repository without asking for your passphrase, start ssh-agent in the background and add your private SSH key to it using ssh-add so the agent inherits the session's SSH_AUTH_SOCK environment variable.

1. Start the SSH Agent and Add Your Key

Run these commands in the same terminal session where you launch your coding agent (e.g., Claude Code, Cursor, OpenCode, or Aider):
bash
# Start the ssh-agent in the background
eval "$(ssh-agent -s)"

# Add your private key (replace id_ed25519 with id_rsa if you use RSA)
ssh-add ~/.ssh/id_ed25519
Use code with caution.
Enter your passphrase once here. It will stay unlocked in memory for this session.

2. Platform-Specific Persistence (Recommended)

So you don't have to re-run ssh-add every time you open a new terminal:

macOS

Add your key to the Apple Keychain once:
bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
Use code with caution.
Then add this to your ~/.ssh/config file so it auto-loads on reboot:
text
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
Use code with caution.

Linux / WSL

Add the following block to the end of your ~/.bashrc or ~/.zshrc so the agent starts automatically and reuses the same socket across terminals:
bash
if [ -z "$SSH_AUTH_SOCK" ]; then
   eval "$(ssh-agent -s)" > /dev/null
   ssh-add ~/.ssh/id_ed25519 2>/dev/null
fi
Use code with caution.

Windows (PowerShell)

Enable the built-in OpenSSH Authentication Agent service as Administrator:
powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
Use code with caution.

3. Verify the Setup

1. Check that the remote uses SSH (not HTTPS):bash
git remote -v
Use code with caution.
It should look like git@github.com:user/repo.git. If it starts with https://, switch it using git remote set-url origin git@github.com:user/repo.git.
2. Test the connection without prompts:bash
ssh -T git@github.com
Use code with caution.
3. Launch your coding agent from that exact terminal so it inherits the active SSH_AUTH_SOCK environment variable.

Security Note for Autonomous Agents

If your coding agent runs autonomously, giving it access to your unlocked personal SSH key allows it to push to any repository your account has access to. To limit risk, consider generating a dedicated Deploy Key (with write access) scoped only to that single repository.
If you tell me:
• Your operating system (macOS, Linux, Windows/WSL)
• Which coding agent you are using (e.g., Claude Code, Cursor, OpenCode, or a Docker/remote container setup)
I can give you the exact configuration or container forwarding steps for your environment.


---

You are still being prompted because Git for Windows uses its own bundled ssh.exe instead of the native Windows OpenSSH client, so it cannot see the Windows ssh-agent service where you added your key. Notice the Unix-style path /c/Users/mikeli94cn/.ssh/id_ed25519 in the prompt—that comes from Git's bundled MSYS2/MinGW OpenSSH.

How to Fix It

Tell Git to use the built-in Windows ssh.exe instead of its bundled version. Run this in PowerShell:
powershell
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
Use code with caution.

Verify the Fix

Test your connection against your CodeHub server on port 2222:
powershell
ssh -p 2222 -T git@github.com
Use code with caution.
Then run git push again—it should authenticate immediately using the Windows ssh-agent without asking for your passphrase.

Optional: Silence the Post-Quantum Warning

If your coding agent gets confused or blocked by the WARNING: connection is not using a post-quantum key exchange algorithm output from OpenSSH 10.1, you can disable that warning for your CodeHub host by adding this to C:\Users\mikeli94cn\.ssh\config:
text
Host github.com
  Port 2222
  WarnWeakCrypto no-pq-kex
Use code with caution.
If you tell me which coding agent you are running (e.g., Claude Code, Cursor, OpenCode) and whether it runs in PowerShell, Git Bash, or WSL, I can make sure the agent inherits the exact same SSH config.
