# Choir launcher

The icon and a link for the Choir Command Center. The app itself opens only for its owner.
This repository is public: never put student information, passwords, private keys or the command center's code here.

The page goes straight to the app. To add the icon to a new device, open it with `?add` on the end.

`library/` does the same for the Stagg Choir Library app (its own icon and link): `/choir-launcher/library/?add`.

`remote/` does the same for the command center's class remote: `/choir-launcher/remote/?add`.

`lessons/` is the student music lessons page (Chris approved it being public, December 23, 2026). It is made by `node site/build.cjs` in the private choir-command-center repo: change it there, not here. The Firebase settings in it are public labels, not a password; the database rules do the protecting.
