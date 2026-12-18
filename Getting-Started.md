# Getting started

1. [Check the operating system and tools](https://github.com/ImAutomating/pterodactyl-installer/wiki/Requirements). Use a disposable VM for a first run. For a live machine, take a snapshot and make sure you can restore it independently.
2. Decide which machine will host the Panel and which will run Wings. For HTTPS, prepare public hostnames that resolve to the right machine. Check both IPv4 and IPv6 records if present.
3. Review the [launcher](https://github.com/ImAutomating/pterodactyl-installer/blob/release-v2/cpanel/pterodactyl.sh) and [installer source](https://github.com/ImAutomating/pterodactyl-installer/tree/release-v2). The command runs downloaded code with administrator privileges.
4. On the target Linux host, open a root Bash shell and run the command below.

```bash
bash <(curl -fsSL https://automating.pw/pterodactyl.sh)
```

## Choose a task

For an empty server, choose **0** for [Panel](https://github.com/ImAutomating/pterodactyl-installer/wiki/Install-Panel), **1** for [Wings](https://github.com/ImAutomating/pterodactyl-installer/wiki/Install-Wings), or **2** for both. Option **2** looks up both releases first. It asks again before starting Wings, so you can stop after Panel.

For an existing installation, use **3** for [V1 readiness](https://github.com/ImAutomating/pterodactyl-installer/wiki/Upgrade-from-V1) or **5** for [routine updates](https://github.com/ImAutomating/pterodactyl-installer/wiki/Updates). Choose **10** to exit.

At a final yes/no confirmation, `yes` and `y` work in any capitalisation. Press Enter to decline. Other prompts may have defaults, so read each prompt before pressing Enter.

**If the menu never opens**, see [launcher errors](https://github.com/ImAutomating/pterodactyl-installer/wiki/Troubleshooting). Avoid running two copies at once.

---

[Automating · Installer wiki](https://github.com/ImAutomating/pterodactyl-installer/wiki/Home) · [Menu](https://github.com/ImAutomating/pterodactyl-installer/wiki/Getting-Started) · [Help](https://github.com/ImAutomating/pterodactyl-installer/wiki/Support)
