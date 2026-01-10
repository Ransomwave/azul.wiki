Learn how Azul structures your project & how to manage it.

## Creating a New Project

The concept of a "project" is a bit symbolic in Azul. Since the source of truth is Studio, your project is essentially any place in Studio where you want to sync files to/from. Azul-specific settings also live within each Studio place.

To start a new sync session with Azul:

1. Open Roblox Studio and create a new place or open an existing one.
2. Open an empty folder on your local filesystem.
3. With the terminal in the local folder, run
   `azul`
4. In Roblox Studio, click on the "Connect" button.

This will start a new sync session between the Studio place and your local folder. Try creating, renaming, or removing a Script from the Explorer, and see it reflected in your local folder!

> [!IMPORTANT]
> Azul is designed to work in a Studio-first workflow. Creating new local files while a sync session is active will not translate into a new Instance in Studio. Instead, create new Instances in Studio _(or, if in VSCode, use a tool like [Verde](https://github.com/dvitash/verde)_).
