# Troubleshooting

Start with the first error and the selected menu option. A failure during database migration needs [recovery](https://github.com/ImAutomating/pterodactyl-installer/wiki/Recovery) before any retry.

| What you see | What to check |
| --- | --- |
| The launcher cannot download the installer | Check DNS, HTTPS access to GitHub, free temporary space and the [release branch](https://github.com/ImAutomating/pterodactyl-installer/tree/release-v2). Wait for connectivity to return before retrying. |
| The menu rejects the operating system | Compare `/etc/os-release` and `uname -m` with the [requirements](https://github.com/ImAutomating/pterodactyl-installer/wiki/Requirements). |
| GitHub lookup or SHA-256 verification fails | Check Python 3, GitHub connectivity and whether the release asset is available. Never bypass verification. |
| An existing Panel or Wings installation was detected | Use **5** to check it. For a 1.x Panel, use **3**. Preserve existing directories. |
| The installer cannot identify Wings | Run `/usr/local/bin/wings version` locally. Check that the binary is a stable 1.x build and that the service uses that path. |
| Panel readiness stops at NGINX or PHP | Review `nginx -t`, `php -v`, the enabled site and the PHP-FPM socket. Compare the layout with the [Panel requirements](https://github.com/ImAutomating/pterodactyl-installer/wiki/Requirements). |
| Wings installed but the node is offline | [Finish node configuration](https://github.com/ImAutomating/pterodactyl-installer/wiki/Install-Wings). Check the hostname, certificate, ports, Docker and Wings service status. |
| Both components are up to date | This is expected. Run the [update simulation](https://github.com/ImAutomating/pterodactyl-installer/wiki/Updates) to exercise the update logic. |
| Another installer is running | Wait for it to finish and check other terminals. Avoid removing a lock while maintenance is active. |

Still stuck? Use the [support checklist](https://github.com/ImAutomating/pterodactyl-installer/wiki/Support) and redact private information before sharing output.

---

[Automating · Installer wiki](https://github.com/ImAutomating/pterodactyl-installer/wiki/Home) · [Menu](https://github.com/ImAutomating/pterodactyl-installer/wiki/Getting-Started) · [Help](https://github.com/ImAutomating/pterodactyl-installer/wiki/Support)
