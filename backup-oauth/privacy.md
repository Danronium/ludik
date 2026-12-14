# Privacy policy — Ludik Backup

Ludik Backup is a personal automation workflow operated by the owner of the Ludik project. When configured, it accesses the owner's Google Drive to store copies of selected GitHub release files. Its requested Google Drive permission can allow access to all files on the owner's Drive, although the workflow is intended to write only to the configured backup folder.

The workflow processes the selected release APK and source archive, release tag, and the Drive folder identifier. Google OAuth credentials are stored as GitHub Actions secrets, not in the public repository. GitHub runs the workflow and may retain execution logs according to its policies. Google processes Drive data according to its policies. The operator is responsible for checking files before publishing and must not put signing keys, passwords, or other secrets in public release archives.

The operator can revoke access at https://myaccount.google.com/permissions and delete backup files from Google Drive. For questions, contact the repository owner via https://github.com/Danronium/ludik/issues; do not post credentials or personal information publicly.
