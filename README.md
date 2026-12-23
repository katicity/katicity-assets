# katicity-assets

The asset pack for the KATICITY HOOK Fatality Lua: 323 files.

| Folder | What |
| --- | --- |
| `csgo/particles/embedded/` | 211 particle files (`.vpcf_c`) and the 10 damage digit images |
| `csgo/materials/particles/` | 102 textures (`.vtex_c`) in 9 folders: 8 kill effect folders and `amphs_world_v2` for the weather |

`manifest.txt` lists every file, one path (relative to `game/csgo`) and its size per line.

## How the script uses it

With "Allow insecure" on, the Lua fetches `manifest.txt` from this repository, checks each file with
`utils.FileExists`, and downloads only the ones that are not already in your `game/csgo` folder. It
never overwrites a file and never writes outside `particles/embedded` and `materials/particles`.

The script downloads without logging in, so **this repository has to be public** for that to work.

## Install by hand

Copy the `csgo` folder into `...\steamapps\common\Counter-Strike Global Offensive\game\` and let it
merge with the `csgo` folder that is already there.
