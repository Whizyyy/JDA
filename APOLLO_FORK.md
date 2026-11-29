# Apollo fork of JDA

Branch `apollo` of https://github.com/Whizyyy/JDA, based on the upstream tag `v6.7.0`.
Published to the WHZY Nexus (`https://nexus.itranslator.app/repository/maven-releases/`) as
`net.dv8tion:JDA:<upstream version>-apollo.<n>`.

The goal is to cut the heap used by the entity cache at several hundred thousand guilds,
without changing the public API.

## Patches

1. **`SnowflakeArrayMap`** (`internal/utils/cache`): a `TLongObjectMap` for values keyed by their own id,
   backed by one sorted array that is replaced on write (lock free reads, shared empty array).
   - Used for every channel's permission overrides (was a `TSynchronizedLongObjectMap` around a
     pre-sized `TLongObjectHashMap` plus a mutex object).
   - Used for the per-guild caches: roles, channels (one map per channel type), emojis, stickers,
     soundboard sounds, scheduled events, voice states.
   - The member cache keeps a trove hash map (it can grow with chunking), created with a small capacity.
   - `keySet()` returns a snapshot. `valueCollection()` iterates a snapshot, but its removals (`remove`, `removeIf`,
     `Iterator.remove`) write through to the map: `ChannelCacheViewImpl` uncaches a deleted channel or thread with
     `valueCollection().removeIf`. apollo.1 and apollo.2 returned an unmodifiable snapshot, so every `CHANNEL_DELETE`
     and `THREAD_DELETE` failed with `UnsupportedOperationException` and left the channel cached (fixed in apollo.3,
     `ChannelCacheViewTest#testRemoveIfOnCompactMaps`). When rebasing, grep for writes through `valueCollection()`
     and `keySet()` on these maps.
2. Cache views share one zero-length array per element type instead of allocating one per view.
3. **Edits carry the default mention policy**: a `MessageEditData` that sets content or components always
   serializes `allowed_mentions` (upstream only does when it was set explicitly). With
   `MessageRequest.setDefaultMentions(none)`, the first edit of a deferred reply can no longer ping
   `@everyone`, roles or users that were not whitelisted (`MessageEditBuilderTest#testTextEditCarriesDefaultMentions`).

Measured on JDK 25 (1M maps, container overhead only):

| Map | Before | After |
|---|---|---|
| Channel overrides, 2 entries, no compressed oops | 616 B | 56 B |
| Channel overrides, 2 entries, compressed oops + compact headers | 464 B | 40 B |
| Empty cache view map | 552 B | 24 B |
| 40 roles | 1 817 B | 360 B |

## Releasing a new version

1. Bump the classifier in `build.gradle.kts` (`apollo.<n>`); a released version cannot be overwritten on Nexus.
2. `./gradlew test publishReleasePublicationToWhzyNexusRepository` (needs `whzyNexusUser`/`whzyNexusPassword`).

## Rebasing on a new upstream release

`git rebase --onto v<new> v6.7.0 apollo`, then fix conflicts in the cache view constructors and in
`GuildImpl`, and run the tests (`SnowflakeArrayMapTest` covers the map itself).
