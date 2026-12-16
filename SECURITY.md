# Security policy

recorder stores AI provider keys only in platform secure storage
(EncryptedSharedPreferences / Keychain), forces custom AI endpoints to HTTPS,
disables Android backups and exports no component except the launcher. Reports
about anything that could leak a stored key or a lesson recording are
especially welcome.

## Reporting a vulnerability

Please report privately through this repository's **Security → Report a
vulnerability** tab (GitHub private vulnerability reporting), not a public issue.
I aim to acknowledge within a few days and to fix or explain within 90 days.
