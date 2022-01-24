# Welcome to the Stream Commander wiki!

## DISCLAIMER

This is a very early iteration of this custom framework. It needs refinement, and is still an active work in progress.
It's not plug and play, and much needs to be done.

## OVERVIEW

This system is an open project that aims to allow persons to add multi-media overlays and media to their streams, without requiring subscriptions to services that offer the same.

In addition, the system uses the new obs-browser stream control functionality to allow scene changes, and other functionality to be accessed via a web personal server installation.

Commands are ingested by URL endpoints via URL query properties. (i.e. https://webhost.xxx/stream_commander/sc.php?command=play?param=sound.wav)
Using this structure we can interface with the system via programmed buttons, or interface with any system capable of calling a custom url (i.e. Streamlabs chatbots readApi functionality)

