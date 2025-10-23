### How to implement track restricted promote/demote permission nodes to a specific track

Example Track:
`builder` => `lead_builder`

It appears for `Paper.jar` MC servers you need to add the following permission nodes.
In the `lead_builder` Group under the `BUILDER` Track
Give these permission nodes.
`luckperms.user.promote` (I assume this lets you pull the command context /)
`luckperms.user.promote.*` (wildcard)
`luckperms.user.promote.builder.*` (another wildcard under the builder track, this also appears to restrict it to the Track, so a player can't user other Tracks unless given the permission node to do so)
`luckperms.user.promote.modify.others` (permission node to modify others)

`luckperms.user.promote.builder.{lead_builder}` = `false` (stops the command from promoting to or above the group)

If you replace `promote` with `demote` it works the same way and restricts the group 