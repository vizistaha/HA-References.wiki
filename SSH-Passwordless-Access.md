Run the adduser command, replacing newusername with the desired username:

`bash`

`sudo adduser newusername`

`sudo usermod -aG sudo newusername`

`ssh-keygen -t ed25519`

`ls -la /home/remoteuser`

`ls -la /home/remoteuser/.ssh`

`sudo chown -R remoteuser:remoteuser /home/remoteuser/.ssh`


Step 1: Generate an SSH Key Pair on Your Local Machine
Open your terminal (Linux, macOS, or WSL/Git Bash on Windows) and use the ssh-keygen command to create a new key pair.

`bash`

`ssh-keygen -t ed25519`

`chmod 700 /home/remoteuser/.ssh`

`chmod 600 /home/remoteuser/.ssh/id_ed25519`

`chmod 644 /home/remoteuser/.ssh/id_ed25519.pub`

-t ed25519: Specifies the modern, recommended encryption type. If your system is old, you might use rsa instead (ssh-keygen -t rsa -b 4096).
You will be prompted with a few questions:
"Enter file in which to save the key (/home/youruser/.ssh/id_ed25519):"
Press Enter to accept the default location.
"Enter passphrase (empty for no passphrase):"
It is highly recommended to enter a secure passphrase. This adds an extra layer of security; you will need to enter this passphrase once per session when using the key.
If you prefer passwordless logins, press Enter to leave it empty.
"Enter same passphrase again:"
Re-enter your passphrase.
Once complete, you will have two files in your ~/.ssh directory:
id_ed25519: Your private key. Keep this file secure and never share it with anyone.
id_ed25519.pub: Your public key. This is the key you will share with servers you want to connect to.
Step 2: Copy the Public Key to the Remote Server
The easiest way to copy your public key to the remote server is by using the ssh-copy-id utility. This tool automatically appends your public key to the remote user's ~/.ssh/authorized_keys file and sets the correct permissions.
bash
ssh-copy-id username@remote_host_ip
Use code with caution.

Replace username with your username on the remote server.
Replace remote_host_ip with the IP address or hostname of the remote server.
Example:
bash
ssh-copy-id remoteuser@192.168.1.100
Use code with caution.

You will be prompted to enter the password for the remote user for this one-time operation.
Alternative: Manual Copying
If ssh-copy-id is not available, you can use cat and ssh in a single command line:

`bash`

`cat ~/.ssh/id_ed25519.pub | ssh username@remote_host_ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`


Step 3: Test the SSH Key Authentication
Once the key is copied, you can test the connection. Log out of any existing SSH sessions and try to connect to the remote server again:

`bash`

`ssh username@remote_host_ip`

When SSH key authentication fails and the system still prompts for a password, it almost always points to a permissions issue on the remote server's files or directories. The SSH daemon is highly restrictive and will ignore keys if the permissions are not set correctly.
Here is a troubleshooting guide to resolve why SSH key authentication is asking for a password:
1. Check Permissions on the Remote Server
The most common cause is incorrect permissions on the remote server's ~/.ssh directory or the authorized_keys file itself. The user must be the only one with write access.
Connect to the remote server using your password for this session, then run these commands:
bash
# Verify permissions of the home directory (must be 755 or 700)

`chmod 755 ~`

# Verify permissions of the .ssh directory (must be 700 - owner read/write/execute only)

`chmod 700 ~/.ssh`

# Verify permissions of the authorized_keys file (must be 600 or 644 - owner read/write only)

`chmod 600 ~/.ssh/authorized_keys`



Once you have run these chmod commands, try exiting the session (exit) and connecting again from your local machine.
2. Verify the Public Key is Correctly Installed
Ensure that your public key (id_ed25519.pub from your local machine) was actually copied correctly to the remote server's ~/.ssh/authorized_keys file.
On the remote server, view the contents of the file:

`bash`

`cat ~/.ssh/authorized_keys`


Check the output: Does the key string start with ssh-ed25519 (or ssh-rsa) and end with your username/hostname comment?
Check for line breaks: The entire key must be on a single, continuous line. If there are line breaks, the key is invalid.
If the key is missing or corrupted, use the ssh-copy-id tool again from your local machine (Step 2 of the setup guide above) to re-copy it cleanly.
3. Check SSH Server Configuration (sshd_config)
The server's SSH daemon configuration might explicitly deny key authentication. This is less common but worth checking.
On the remote server, open the configuration file with a text editor:

`bash`

`sudo nano /etc/ssh/sshd_config`


Ensure the following lines are set correctly (uncomment them if they have a # in front):
PubkeyAuthentication yes
AuthorizedKeysFile      .ssh/authorized_keys
PasswordAuthentication  yes  # Keep this as 'yes' until key auth works
After making any changes to this file, restart the SSH service:

`bash`

`sudo systemctl restart sshd`


4. Use Verbose Output for Debugging
If all else fails, use the verbose flag (-v) when connecting from your local machine. This will print diagnostic messages and often pinpoint exactly why the key was rejected:

`bash`

`ssh -v username@remote_host_ip`


