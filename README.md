# Tuxemon Wilds

**Tuxemon Wilds** is a game of monster catching, building and survival in an open world,
played together on a server. It is in an alpha. This repository holds the releases
(the game for Windows, Linux and Android, and the dedicated server), a template to run
the server with AMP, and the testers' tickets.

## Get the game
Download it from the [newest release](https://github.com/Burgersim/tuxemon-wilds/releases/latest):
`...-setup.exe` for Windows, the `.AppImage` or `.flatpak` for Linux, the `.apk` for
Android. The game tells you on its title screen when a new version is out, and the
Windows setup and the AppImage update themselves.

## For Tuxemon
[`for-tuxemon/`](for-tuxemon/) holds follower sprites for all 393 Tuxemon and German
names and descriptions, made from Tuxemon's designs and given back to the Tuxemon project
(CC BY-SA 4.0).

## Found a bug? Have an idea?
Open a [ticket](https://github.com/Burgersim/tuxemon-wilds/issues/new/choose) (a GitHub account is needed)
and pick "Bug report" or "Idea or feedback". English or German, whatever is easier.

## Run a server with AMP
A template for [AMP](https://cubecoders.com/AMP) (CubeCoders' Generic Module).

1. In AMP: **Configuration -> Instance Deployment**, add the configuration repository
   `Burgersim/tuxemon-wilds:main`, press **Fetch**, reload the page.
2. **Create Instance**, choose **Tuxemon Wilds**, then **Manage** it.
3. On its status page press **Update**: AMP downloads the newest server from this
   repository's releases.
4. Look through **Configuration -> Tuxemon Wilds** before the first start (the world's
   settings shape the land for good), then **Start**. The first start takes about a minute.
5. Make accounts in AMP's console: `/adduser <name> <password>`, `/op <name>`
   (or set Registration to Open).

Players connect with the Tuxemon Wilds game of the same version to the machine's
address, UDP port 7777 (AMP's port setting). Open that port in the machine's firewall,
and forward it in the router for players outside the local network.

**Updating:** stop the server, press **Update**, start it again. The world stays.

## What is in here
The template files AMP reads, and in each release the server for Linux and Windows
with its data packs. The Tuxemon data pack holds monsters, techniques and pictures
from the [Tuxemon project](https://github.com/Tuxemon/Tuxemon) under CC BY-SA 4.0 and
other free licences; its credits are inside the pack.
