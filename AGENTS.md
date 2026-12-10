# aiui-zaisen

Keihan Main Line train-position agent for Rokid Glasses.

Fetches the official Keihan train-position JSON
(https://www.keihan.co.jp/zaisen-up/trainPositionList.json) and renders
train positions between stations on the Keihan Main Line
(Yodoyabashi KH01 - Demachiyanagi KH42) in a glasses-native list.
Voice launch name should stay short, e.g. "zaisen".
Personal use only; do not submit for store review.

Note: zaisen is also embedded in aiui-odekake (combo agent).
Standing rule (user, 2026-11-17): functional fixes here must
be ported to odekake too — edit this agent, then re-run
`../aiui-odekake/tools/merge.py` and rebuild odekake in Studio.

Studio updates: since zai-b45 (2026-12-10) this project
also has a laptop staging folder,
J:\claude-dev\work\AIUIstudio\zaisen (folder name = the
Studio project name), kept current by Muse over SSH;
the user imports it (Import from local folder -> Upload
to cloud) and Muse verifies + repackages in Studio.
zai-b45: Studio 1.0.12, package
9c7d0d42a56e443bbc58348e30dc435f-1796895641503.aix
(23.00 KB); the .aix index.ink is byte-identical to
this repo. Note: the import replaced the Studio
project's file set with the folder's (app.js, app.json,
package.json, AGENTS.md, README.md, pages/) - if the
cloud project ever carried extra files (e.g. tools/),
they do not survive an import.
DEVICE-VERIFIED 2026-12-10 (user): footer shows
zai-b45, and a reload within 10 s of the previous one
now goes through (the removed guard stays removed).
