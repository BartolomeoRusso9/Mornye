# Downloads on a server: where each part stands

The overview for the "Downloads on a server" work: Mornye starts downloads on
a paired Mornye for Python server (a NAS) and follows them over Mornye Link,
modelled on FLACintosh's Download shelf. User documentation:
[docs/server_downloads.md](../server_downloads.md).

Snapshot of 2026-12-09. The phase branches were still being written when this
was taken: names and test files below are what was on disk then. Update the
PR column as each PR opens.

## Phases

| Phase | Repository and branch | PR | State on 2026-12-09 |
| --- | --- | --- | --- |
| Base: several computers over Link | Mornye `feat/link-multi-computer` | [mornyeapp/Mornye#1046](https://github.com/mornyeapp/Mornye/pull/1046) | Open. Every Mornye phase is stacked on it. |
| 1. `downloads.jobs` on the server | Mornye-Python `claude/link-download-jobs-7fa622` | not opened | Staged, not committed. Protocol page and CHANGELOG entry written. |
| 2. Download host and job provider | Mornye `claude/link-download-host-ea558c` | not opened | Uncommitted. `link_download_host.dart`, `link_download_jobs.dart`, protocol constants. No strings yet. |
| 3. "This device \| Server" in Downloads | Mornye `claude/server-downloads-section-e80406` | not opened | Uncommitted. 26 strings (en, it), `link_server_downloads_source.dart`. |
| 4. "Download on <host>" in menus and selection | Mornye `claude/download-on-server-actions-c89740` | not opened | One WIP commit carrying a copy of Phase 2's host file, to drop on rebase. 3 strings (en, it). |
| 5. End of a job: library, notification, Save offline | Mornye `claude/server-download-finish-7336ee` | not opened | One WIP commit carrying a copy of Phase 2, to drop before the PR. Direct download needs [mornyeapp/Mornye#1093](https://github.com/mornyeapp/Mornye/pull/1093). |
| 6. Documentation, CHANGELOG, this report | Mornye `claude/server-downloads-b0d58f`; Mornye-Python `docs/link-server-downloads` | this PR | Done. |

Phases 4 and 5 each carry their own snapshot of Phase 2's
`link_download_host.dart`. Once Phase 2 is merged, both must rebase onto it
and drop those WIP commits, or the three copies will conflict.

Phase 2 dropped one step of the plan's host choice: hosts do not announce
whether they run headless or serve a NAS library, so with several hosts and
no saved choice the phone picks the host that plays, else the first paired
one. The docs describe that.

## Tests: covered and missing

| Phase | Covered | Missing |
| --- | --- | --- |
| 1 | `tests/test_link_download_jobs.py`, 14 tests: `POST` answers the job, real progress, newest first and capped at 100, title/kind/cover, every action on a waiting job, pause and cancel of a running job, unknown actions refused, another account's job `not_found` and not listed, subscription snapshot then deltas, flat list unchanged, feature announced only with a controllable queue, progress across a restart, retry. | The 500-track limit (`invalid`) is not tested in that file. |
| 2 | No test file yet. | Units: host choice (saved, single host, active host, first host, saved host unpaired), job parsing and deltas, fallback to the flat list without `downloads.jobs`, locally hidden jobs per `serverId`. |
| 3 | No test file yet. | Widgets: no host, one host, two hosts, offline; job actions; "Remove completed"; "Show all" from Devices. |
| 4 | No test file yet. | Widgets: song menu, "Download all" destination sheet, selection bar sends only the chosen tracks, artist discography. |
| 5 | No test file yet. | Library refresh when a job finishes, notification text, Save offline through #1093 with and without signed urls. |

The plan's Phase 6 test list is the target for phases 2 to 5. Each phase
session runs its own `flutter test`; this PR adds no code.

## Merge order

1. **Mornye-Python, Phase 1.** Independent: it can merge at any time. Older
   apps see the flat list unchanged.
2. **mornyeapp/Mornye#1046** (`feat/link-multi-computer`).
3. **Phase 2**, rebased on `main` once #1046 is in.
4. **Phases 3, 4 and 5**, in any order, each rebased on Phase 2 with its WIP
   snapshot dropped. Phase 5's direct download waits for #1093; the rest of
   Phase 5 does not.
5. **Phase 6** (this PR) last, after checking that the labels in
   `docs/server_downloads.md` and the CHANGELOG entry still match the merged
   strings. Then add the phase PR numbers to the CHANGELOG entry, as
   `(#1046, #…)`.

## Translations

`crowdin.yml` uploads `app_en.arb` only and downloads every
`app_%locale%.arb`. Italian is therefore Crowdin's: an Italian string written
by hand in `app_it.arb` is not uploaded and the next Crowdin export (such as
mornyeapp/Mornye#793) can replace it. Upload the Italian of these phases to
Crowdin (`crowdin upload translations -l it`, or by hand in the project) when
they merge. No change to `crowdin.yml` is needed: new keys reach Crowdin from
`app_en.arb`.

New keys on the branches when this was written:

| Phase | Keys | Italian |
| --- | --- | --- |
| 2 | none yet; *Server for downloads* (`Server per i download`) is still to come | — |
| 3 | 26 `serverDownloads*` keys | all present |
| 4 | `linkDownloadDestinationTitle`, `linkDownloadDestinationThisDevice`, `linkDownloadDiscographyOnHost` | all present |
| 5 | none yet; the notification ("12 songs downloaded on <host>") is still to come | — |

Problems found:

1. **"Download on <host>" is English in Italian.** Phase 4's song and album
   actions reuse `linkDownloadOnDesktop` ("Download on {name}"), whose Italian
   is still `Download on {name}`. Phase 3's paste dialog
   (`serverDownloadsPasteLinkTitle`, same English) says `Scarica su {name}`.
   Translate in Crowdin: `linkDownloadOnDesktop` → `Scarica su {name}`,
   `linkDesktopDownloads` → `Download su {name}`,
   `linkDownloadQueuedOnDesktop` → `{count, plural, =1{1 brano in coda su
   {name}} other{{count} brani in coda su {name}}}`, and the four
   `linkDownloadStatus*` (`In attesa`, `Download in corso`, `Fatto`,
   `Non riuscito`).
2. **The same text under two keys.** `This device` is both
   `serverDownloadsThisDevice` (Phase 3) and
   `linkDownloadDestinationThisDevice` (Phase 4); `Download on {name}` is both
   `serverDownloadsPasteLinkTitle` and `linkDownloadOnDesktop`;
   `Already there` is both `serverDownloadsTrackSkipped` and
   `linkTransfersSongAlreadyThere`. Prefer one key each, so translators do
   not translate them twice and differently.
3. **Two prefixes.** Phase 3 uses `serverDownloads*`, Phase 4 `linkDownload*`.
   Either is fine; pick one for the keys still to come (Phase 2's setting,
   Phase 5's notification).
4. **The settings title is stale in Italian**: `linkSettingsTitle` is
   "Mornye on other devices" in English and `Mornye on your computer` in
   Italian, an older English text. The docs say *Mornye on other devices*.
5. **`offlineSave`** ("Save offline", used by Phase 5) has no Italian.

Glossary for the remaining strings:

| English | Italian |
| --- | --- |
| Download on {name} | Scarica su {name} |
| Download to (destination sheet) | Scarica su |
| Server for downloads | Server per i download |
| Downloads on the server (feature name) | Download sul server |
| This device \| Server | Questo dispositivo \| Server |
| Remove completed | Rimuovi completati |
| {n} songs downloaded on {name} | {n} brani scaricati su {name} |
| Pause, Resume, Cancel, Retry | Pausa, Riprendi, Annulla, Riprova |

To list the keys again after the branches move, compare each worktree's
`app_en.arb` with `feat/link-multi-computer` and look the keys up in its
`app_it.arb`.

## Manual tests on a device

- [ ] **Pair a NAS**: Mornye for Python in Docker with `--web` and
  `MORNYE_LINK=1`; pair by LAN address with the PIN; the Server segment
  appears in Downloads.
- [ ] **One host**: send an album from its header, a song from its menu and
  three songs from a selection; each is one job with "n of m" and the song
  downloading. Pause, resume, cancel and retry each work.
- [ ] **Two hosts** (NAS and a Mac): *Server for downloads* appears; choose
  the NAS, move playback to the Mac in Devices, and new downloads still go to
  the NAS.
- [ ] **Old host**: a Mornye for Python without `downloads.jobs` (or the
  desktop app) shows the flat list, no job actions, and the "Update Mornye on
  <host>" hint; downloads still queue.
- [ ] **Offline**: stop the container; the header says offline and actions
  are unavailable; start it again and the queue comes back without
  duplicates.
- [ ] **Multi-user**: with `--web-multiuser`, jobs of another account are not
  listed.
- [ ] **End of a job**: the songs appear in the server's library on the phone
  without a manual rescan; the notification names the host; Save offline
  copies them (with #1093, check the server log for the direct download).
- [ ] **Limits**: a selection over 500 songs reports the error instead of
  failing silently.
- [ ] **Remove completed** hides finished jobs on this phone only; the web
  page still lists them.
- [ ] Repeat the visible checks in Italian.
