# Save-Pilot-Implemented

**Save-Pilot-Implemented v1.0.0 Beta 3** adds experimental mission switching for manual PS5 saves opened through Data Transfer. The mission picker now shows when preparation starts, succeeds or fails.

### Changes in Beta 3

- Choose a mission from the Missions tab on eligible manual PS5 saves.
- Read the observed 4101 story format alongside 4099 and verify the story header after editing.
- Keep autosaves, prison recovery and checkpoint replacement out of the PS5 transfer picker.

### Getting started

1. Download **Save-Pilot-Implemented-v1.0.0-beta.3-win-x64.zip** under Assets and extract the entire folder. Use Windows x64 with .NET Framework 4.8 and a default browser.
2. Close the game and back up your complete save collection. Keep the original download separate.
3. Run **Save-Pilot-Implemented.exe** and keep the launcher open. Python and Node.js are included.
4. Open a spare manual save, go to **Missions**, choose a target and click **Prepare mission**. Review the result before sending anything back. Preparation only edits the copy on your computer.

### Testing and limitations

**Physical PS5 gameplay remains unverified.** On Windows, the editor prepared Protective Custody on six downloaded PS5 file copies and confirmed the target was active after writing. This checks file preparation only. Console transfer back, mission start and mission completion still need testing.

The picker maps 93 of 97 main missions. Some selectable targets fail to switch. See MISSION-LIMITATIONS.md in the ZIP. The menu title may lag behind, map fog remains, and skipping can affect rewards or story outcomes. Local prison recovery replaces world progress. Full checkpoint replacement replaces the entire edited copy.

### Credits

Unofficial modification by [Dimosthenis Vasilkaridis (Dimos11)](https://github.com/Dimos11), based on [Save Garage 1.69.1 by NotHGM and contributors](https://github.com/NotHGM/save-garage). The original maintainers do not endorse, maintain or support this build. The planner adapts [Ethan Aldrich's gta6-save-editor](https://github.com/0x000NULL/gta6-save-editor).

The Windows ZIP includes the matching editor and launcher source, build instructions, credits and license notices. GitHub's automatic source archives reflect the tagged repository, which differs from this portable build.

## Licenses and credits

The modified editor retains the [GNU GPL v3](LICENSE) and [additional terms](NOTICE). See [Credits](CREDITS.md), the [planner license](engine/storygraph/LICENSE), [Python notices](python/LICENSE.txt) and [Node notices](runtime/NODE-LICENSE.txt). Game-derived story data, checkpoints and artwork are distinct from the source code licenses. This unofficial tool is independent of Rockstar Games and Take-Two Interactive.
