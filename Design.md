slack-emoji-exporter should support the following use cases:

User-Provided Target Directory? | User-Provided Target Archive File? | Derived Archive Filename | Expected Use Case
---: | ---: | --- | ---
✅ | ❌ | `{slack_workspace}`_exported_emojis.tar.gz | 1. If the user-provided directory does not contain the derived archive filename, a new archive file is created as the derived filename. All emojis from `{slack_workspace}` are downloaded and an emoji metadata file is created.<br/><br/>2. If the user-provided directory does contain the derived archive filename, the latest emoji metadata is fetched from `{slack_workspace}`, the archive is extracted into a temp directory, the archive's emoji metadata is loaded into a HashSet(?), any emojis from the latest that do not have a matching emoji in the HashSet(?) (TODO: determine set value [does changing an emoji that has the same name create a different link?]) are added to the archive's emoji metadata and downloaded into the archive, and the archive is resaved at its original filepath.

## Takeaways

* An existing archive's emojis are never deleted. If this behavior is desired, this could be a new feature that is opt-in per a CLI flag.