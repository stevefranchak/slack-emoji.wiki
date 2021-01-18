# Old Design Brainstorming

I am no longer planning on going with a design that generates the archive for the user. In retrospect, this unnecessarily complicates the project and locks the user into using whichever archive format that I choose. We'll simply work with dumping all emojis and metadata into a provided target directory and update the same directory on subsequent runs. Then the user can simply archive the directory however they most feel comfortable. I'll be creating another wiki page to brainstorm my thoughts on that design.

User-Provided Target Directory? | User-Provided Target Archive File? | Derived Archive Filename | Expected Behavior
---: | ---: | --- | ---
✅ | ❌ | `{slack_workspace}`_exported_emojis.tar.gz | 1. If the user-provided directory does not contain the derived archive filename, a new archive file is created as the derived filename. All emojis from `{slack_workspace}` are downloaded and an emoji metadata file is created.<br/><br/>2. If the user-provided directory does contain the derived archive filename, <ol><li>the latest emoji metadata is fetched from `{slack_workspace}`</li><li>the archive is extracted into a temp directory</li><li>the archive's emoji metadata is loaded into a HashSet(?)</li><li>any emojis from the latest that do not have a matching emoji in the HashSet(?) (TODO: determine set value [does changing an emoji that has the same name create a different link?]) are added to the archive's emoji metadata and downloaded into the archive</li><li>the archive is saved at its original filepath (the original archive will be moved to `{slack_workspace}`_exported_emojis.tar.gz.bak until the new archive is successfully saved).</li></ol>
❌ | ✅  | |
✅ | ✅  | N/A | This isn't possible. The single required positional argument for the target archive's filepath will either point to an existing directory or will be a filename within an existing directory that either exists or does not yet exist.

## Takeaways

* An existing archive's emojis are never deleted. If this behavior is desired, this could be a new feature that is opt-in per a CLI flag.
* Before doing _anything_ if there is an existing archive file, the program must check that the file `{archive}`.bak does not already exist. If it does, the program should cowardly abort.
  * Possible feature: opt-in CLI flag to always save the backup archive. Backup archives will need to be numerically sequenced. The program will not cowardly abort if a backup file already exists; instead, it will determine the new backup's filename based on the existing backup filenames. Kind of like rotating logs except not.
    * Possible feature add-on: Specify a totally different directory to save accumulated backups. Or maybe any ol' backup even if you don't want it saved?
* Should there be a live-dangerously CLI flag that does not create a backup of the archive?

## Other Considerations

* Give more options on how to pass the `SLACK_TOKEN` to the program. Currently, the only way to provide it is via an environment variable.
* Instead of passing everything via CLI, allow the user to set up a config file?
  * This will probably require all CLI args to be optional args.
  * Need to define precedence.