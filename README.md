# Tuxemon Wilds for AMP

A template for [AMP](https://cubecoders.com/AMP) (CubeCoders' Generic Module) to run a
**Tuxemon Wilds** dedicated server: monster catching, building and survival in an open
world, played together. The game is in an alpha.

## Use it
1. In AMP: **Configuration -> Instance Deployment**, add the configuration repository
   `Burgersim/tuxemon-wilds-amp:main`, press **Fetch**, reload the page.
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
