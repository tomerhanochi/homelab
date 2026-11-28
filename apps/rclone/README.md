# rclone SFTP

The SFTP server exposes the existing books, movies, music and shows directories at
`sftp.tomerhanochi.com`. Connect with an SFTP client and an authorized SSH private
key; `tomer_hanochi` can be used as the login name. The simple authorized-keys mode grants
every listed key access to the same directories; it does not enforce a username or
provide separate user accounts.

The server host key and authorized public keys are stored as SOPS-encrypted files.
To authorize another client, add its public key to `authorized-keys.sops.txt` with
SOPS. The host key must remain stable to avoid changing the server fingerprint.
The deployment runs as UID/GID 1000, so access also depends on filesystem ownership
and permissions. Directory entries are cached for 10 seconds.
