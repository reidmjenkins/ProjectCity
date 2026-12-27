---
name: project-city-setup
description: "Project City (Steam game): Godot 4.7.2 .NET + C#, strict separation from all other projects, engine choices and folder layout"
metadata:
  node_type: memory
  type: project
  originSessionId: 1da31cba-f0a2-4213-928c-dbdb789e6d93
  modified: 2026-11-23T04:12:22.531Z
---

The user's Steam game, working title "Project City" (started 2026-11-22; genre/idea not chosen yet as of 2026-11-22), keeps ALL its files in `C:\Users\reidm\Desktop\ProjectCity`. Nothing for the game may be created in, or change, any other folder: `Desktop\Calendar Program` (PocketManager, the user's live RV-park app), `Desktop\JasperDoku`, `Desktop\Report Program`, or anywhere else. The one exception the user asked for is a Godot shortcut on the Desktop.

**Why:** the user requires the game to be completely separated, so it can never disturb the live business app or their other projects. They expect it to be large and long-running.

**How to apply:** before writing any file, check that the path is inside ProjectCity. Don't reuse PocketManager's githooks, settings or workflow rules here.

Setup decided 2026-11-22:
- Godot 4.7.2 .NET edition, installed with winget without admin rights, so there is no PATH alias. The exe is in `%LOCALAPPDATA%\Microsoft\WinGet\Packages\GodotEngine.GodotEngine.Mono_...\Godot_v4.7.2-stable_mono_win64\`. .NET 8 SDK 8.0.428.
- C# was chosen so the engine-free game rules can live in `scripts/Core` (no `using Godot;`) and data in `data/` as JSON. Both could survive a move to another engine.
- Godot was chosen over Unity knowing that console ports would need a porting company.
- Git repo on branch `main`. First commit made 2026-11-22. Remote: private https://github.com/reidmjenkins/ProjectCity.git. Commit identity (repo-local config): `reidmjenkins` / `284139684+reidmjenkins@users.noreply.github.com`. Do NOT copy the identity from the Calendar Program project; its email is not correct here. First push done 2026-11-22. `ProjectCity/.claude/settings.json` allows `git push` (user asked) and keeps "ask" rules for deletes/force-push/hard reset, copied from Calendar Program's safety list. Git LFS is installed for later art/audio.

Related: [[user-profile]], [[deletion-care]].
