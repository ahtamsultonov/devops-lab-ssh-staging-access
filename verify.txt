== Key-based login ==
PASS  you have a key pair (ed25519 or rsa) in ~/.ssh
PASS  your private key is mode 600
PASS  ~/.ssh/config has the alias clippy-staging
PASS  you logged in to clippy-staging with your key, not a password
PASS  the server's .ssh directory is 700 and authorized_keys 600
== Hardening ==
PASS  password login is disabled in the config
PASS  keyboard-interactive login is disabled too (PAM can bring passwords back)
PASS  root login is disabled in the config
FAIL  only deploy may log in (AllowUsers)
PASS  X11 forwarding is off
PASS  the RUNNING daemon refuses passwords (you reloaded it)
PASS  the config is valid (sshd -t)
== Transfer and tunnel (the tunnel is optional, Part 5: INFO only) ==
PASS  clippy-1.4.0.tar.gz arrived in ~deploy/uploads intact
INFO  not yet: tunnel.txt contains the dashboard secret
== Hygiene ==
PASS  ssh_config_snippet has Host, HostName, Port 2222, User and IdentityFile
PASS  no private key was committed to this repository

1 check(s) failed, 14 passed




<------------------------------------------------------------------------------------------------>

sudo ./verify-teardown.sh
PASS  user deploy is gone
PASS  the lab SSH daemon is not running (port 2222 free)
PASS  the private dashboard is stopped
PASS  /etc/clippy-ssh is gone
PASS  /var/lib/clippy-ssh is gone
PASS  your ~/.ssh/config no longer has the clippy-staging block
PASS  your known_hosts no longer lists [127.0.0.1]:2222
FAIL  no tunnel to the lab dashboard is left open (port 8000)

NOT CLEAN: 1 leftover(s). Finish the tear down steps and run this again.