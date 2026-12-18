# Frequently asked questions

### Does opening the installer update my server?

Opening the menu fetches the current Automating installer. Choose **5** to check component versions. Changes to Panel or Wings require a separate selection and confirmation.

### Why does the installer say release candidate when Panel is stable?

The banner identifies Automating's installer build. Panel and Wings have independent releases. Fresh installs select stable Panel 2.x and Wings 1.x builds. The [V1 migration](https://github.com/ImAutomating/pterodactyl-installer/wiki/Upgrade-from-V1) has a fixed destination of Panel 2.0.0.

### Can I use one server for both components?

Yes. Choose **2** on an empty machine. You still need to [configure the node](https://github.com/ImAutomating/pterodactyl-installer/wiki/Install-Wings) after installation. If you already have Panel, choose **1** to install Wings alone.

### Does option 8 update all my nodes?

It only checks components on the current machine. Run **5** and then **7** where needed on each remote Wings node.

### Can I test without downgrading?

Yes. The [simulation](https://github.com/ImAutomating/pterodactyl-installer/wiki/Updates) runs with temporary files and simulated services. It does not need a real Panel or node.

### Can I undo an update?

Wings attempts to restore its previous binary if replacement fails. A Panel database migration has no automatic rollback. Keep a verified snapshot and follow [Recovery](https://github.com/ImAutomating/pterodactyl-installer/wiki/Recovery).

### Can I run this in my website hosting account?

Run the installer on the Linux machine that will host Panel or Wings. The website serves the launcher. A shared hosting account without root and system services cannot run the installation.

---

[Automating · Installer wiki](https://github.com/ImAutomating/pterodactyl-installer/wiki/Home) · [Menu](https://github.com/ImAutomating/pterodactyl-installer/wiki/Getting-Started) · [Help](https://github.com/ImAutomating/pterodactyl-installer/wiki/Support)
