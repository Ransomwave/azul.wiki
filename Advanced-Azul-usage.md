Azul can be used in more advanced ways to suit specific needs. This section covers some of the advanced usage scenarios and configurations.

## Per-place Daemon Configuration

Azul allows you to configure the daemon on a per-place basis. This means you can have different settings for different projects, while collaborators will automatically use the correct configuration when they access a place.

To set up per-place daemon configuration, create a ModuleScript in `ServerStorage.Azul` named `Config`. Inside this ModuleScript, return a table with the desired configuration options.

| Option                   | Type                      | Description                                                                                                                                                                          |
| ------------------------ | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `port`                   | `number`                  | The TCP port the daemon should listen on. Defaults to `8080`.                                                                                                                        |
| `debugMode`              | `boolean`                 | If set to `true`, the daemon will emit extra debug logs during the Studio plugin/daemon handshake.                                                                                   |
| `deleteOrphansOnConnect` | `boolean`                 | If set to `true`, the daemon will delete files in the sync directory that are not mapped to any instances when it connects. This helps keep the local mirror clean between sessions. |
| `pushMappings`           | `table` of configurations | Pre-specify how folders in your filesystem will be synced back into Roblox. **Lets you push using just `azul push`, instead of manually specifying paths each time.**                |

```lua
-- ServerStorage/Azul/Config
-- Returned table is sent to the Azul daemon when it connects.

return {
    -- TCP port the daemon should be listening on (defaults to 8080 in the CLI config).
    port = 8080,

    -- Emit extra debug logs from the Studio plugin/daemon handshake.
    debugMode = false,

    -- When the daemon connects, delete files in the sync directory that are
    -- not mapped to any instances. Keeps the local mirror clean between sessions.
    deleteOrphansOnConnect = true,

    -- One or more push mappings: each maps a local folder into a DataModel path.
    pushMappings = {
        -- Push mapping 1; map "Packages" folder to "ReplicatedStorage.Packages":
        {
            -- Local folder to push (relative to the repo root where you run `azul push`).
            source = "Packages",
            -- Destination path segments inside Studio (dot-separated in UI becomes array here).
            destination = { "ReplicatedStorage", "Packages" },
            -- If true, wipe all children under the destination before applying the push.
            destructive = true,
        },

        -- Push mapping 2; map "src/Server" folder to "ServerScriptService.Server":
        {
            source = "src/Server",
            destination = { "ServerScriptService", "Server" },
            -- Keep existing children that aren't in this snapshot.
            destructive = false,
        },
    },
}
```

## Package Management

Using per-place daemon configuration, you can set up Azul to manage packages in your Roblox places. By defining push mappings in the configuration, you can ensure that specific folders in your repository are synchronized with designated locations in the DataModel.

> [!IMPORTANT]
> Note that Azul is not compatible with Rojo projects. Sadly, much of the package ecosystem on Roblox relies on Rojo. **In the future, Azul will support parsing Rojo projects too.**

> [!CAUTION]
> When using destructive push mappings, be cautious as this will remove any existing children in the destination path that are not present in the source folder.
