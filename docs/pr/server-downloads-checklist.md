# Downloads on a server: where each part stands

The overview for the "Downloads on a server" work: Mornye starts downloads on
a paired Mornye for Python server (a NAS) and follows them over Mornye Link,
modelled on FLACintosh's Download shelf. User documentation:
[docs/server_downloads.md](../server_downloads.md).

Updated 2026-12-10, after phases 1 to 5 opened their PRs.

## Phases

| Phase | Branch | PR | Base |
| --- | --- | --- | --- |
| Base: several computers over Link | `feat/link-multi-computer` | [mornyeapp/Mornye#1046](https://github.com/mornyeapp/Mornye/pull/1046) | `main` |
| 1. `downloads.jobs` on the server | Mornye-Python `claude/link-download-jobs-7fa622` | [mornyeapp/Mornye-Python#320](https://github.com/mornyeapp/Mornye-Python/pull/320) | `main` |
| 2. Download host and job provider | `claude/link-download-host-ea558c` | [BartolomeoRusso9/Mornye#6](https://github.com/BartolomeoRusso9/Mornye/pull/6) | `feat/link-multi-computer` |
| 3. "This device \| Server" in Downloads | `claude/server-downloads-section-e80406` | [BartolomeoRusso9/Mornye#7](https://github.com/BartolomeoRusso9/Mornye/pull/7) | Phase 2 |
| 4. "Download on <host>" everywhere | `claude/download-on-server-actions-c89740` | [BartolomeoRusso9/Mornye#9](https://github.com/BartolomeoRusso9/Mornye/pull/9) | Phase 2 |
| 5. End of a job: library, alert, Save offline | `claude/server-download-finish-7336ee` | [BartolomeoRusso9/Mornye#8](https://github.com/BartolomeoRusso9/Mornye/pull/8) | Phase 2 |
| 6. Documentation, CHANGELOG, this report | `claude/server-downloads-b0d58f`; Mornye-Python `docs/link-server-downloads` | [BartolomeoRusso9/Mornye#5](https://github.com/BartolomeoRusso9/Mornye/pull/5); [mornyeapp/Mornye-Python#319](https://github.com/mornyeapp/Mornye-Python/pull/319) | `feat/link-multi-computer`; `main` |

Phase 2 has two commits of its own; phases 3, 4 and 5 have one each on top of
Phase 2.

### State of the bases

- **The maintainer merged mornyeapp/Mornye#1046 and #1093 into a private
  `main` and closed both PRs on 2026-12-09.** The public `main` has neither:
  it is still at `a5ee06b1a` (the 5.5.1 notes). The Mornye PRs above live in
  the fork for that reason. The final PRs go to `mornyeapp/Mornye` once the
  public `main` has #1046, so their numbers will change. Add those numbers to
  the CHANGELOG entry then, as `(#…, #…)`.
- mornyeapp/Mornye-Python#320 and #319 are independent of the Mornye side.
  #319 touches only `docs/guide/link-server.md`, which #320 does not change.

## What each phase does (as the docs describe it)

- **2**: host choice. The saved choice wins, else the only computer that
  downloads, else the one that plays when it downloads, else the first paired
  one. Phones never download. The plan's "prefer the headless/NAS host" step
  was dropped, because no host announces that. Settings → Mornye on other
  devices → *Server for downloads* (two or more computers) offers
  *Automatic* and each computer. The jobs provider follows any paired host,
  falls back to the flat list grouped by `<job>:` without `downloads.jobs`,
  and hides finished jobs locally per `serverId`.
- **3**: *This device | Server* on the Library's Downloads page.
  - Host header: connected, reconnecting or offline; *Change server*;
    *Pair a server*.
  - Jobs show their progress and state-dependent Pause, Resume, Cancel and
    Retry buttons. There are no swipe actions.
  - A job's tracks show their outcome and an *In Library* badge.
  - *Remove completed*, *Paste link* and *Search to download* (the app's own
    search).
  - Devices sheet → *Show all*.
  - The "In library" badge in search, planned, was not built.
- **4**: *Download on <host>* in the song menu (phone sheet and desktop
  context menu). Long press or right-click on *Download all* opens *Download
  to*: *This device* or the host; a plain tap stays local. Album, playlist
  and Library selection bars send only the chosen songs; the Search tab has
  no selection. *Download discography on <host>* sends a catalog URL for a
  service artist, else the albums' songs. Requests over 500 songs go in
  batches of 500. A confirmation snackbar has *View*, which opens the Devices
  sheet.
- **5**: each finished job counts once per host (job id plus
  `finished_at`, at most 200 kept), and the first look at a host replays
  nothing. The phone waits up to 45 s for `catalog.changed`, then rescans
  the host's library itself. The alert is a snackbar in the app and a local
  notification otherwise; *Server download alerts* switches it off. It needs
  `downloads.jobs`. `linkSaveDownloadJobOffline` exists, with no button yet.

## Open problems across phases

1. **Save offline has no button.** Phase 5 provides
   `linkSaveDownloadJobOffline` and leaves the button to "the Server
   section's PR". Phase 3 opened before that function existed and does not
   call it. A small follow-up on the job page is needed after both merge. The
   docs say the button "is prepared but not shown yet".
2. **The Devices sheet's flat list freezes.** The host keeps one download
   stream per phone. Phase 5's `linkDownloadCompletionProvider` is watched at
   the app root, so on a `downloads.jobs` host the phone stays subscribed to
   jobs, and the Devices sheet's flat list for that host stops getting pushes.
   Phase 3 added only *Show all* to the sheet. Fix: have the sheet read
   `linkDownloadJobsProvider` on such a host (noted in #6).
3. **Phase 4's *View* opens the Devices sheet**, not the Server section.
   After Phase 3 merges, point `openLinkServerDownloads` at the section.
4. **Save offline on large jobs**: it reads the host's flat queue (the newest
   200 songs), so an old, large job may be found only in part.
5. **`app_en.arb` and `app_it.arb` conflict on merge.** Phases 3, 4 and 5
   each add keys to both files on top of Phase 2. A trial `git merge-tree` on
   2026-12-10 gives a conflict in both files between Phase 3 and Phase 5.
   Phase 4 merges cleanly with either, but a later rebase can still move the
   conflict. Keep both sides: apart from Phase 2's keys, which are identical
   on every branch, they share no keys. Then regenerate with
   `dart scripts/gen_l10n.dart`.

## Tests

| Phase | Tests in the PR | Not covered |
| --- | --- | --- |
| 1 | `tests/test_link_download_jobs.py`, 14 tests. Covered: snapshot and real progress; newest first, capped at 100; title, kind and cover; every action on waiting and running jobs; refused actions; owner isolation; jobs subscription and deltas; flat list unchanged; feature announced only with controls; progress across a restart; retry. Full suite 3727 passed. | The 500-track refusal. |
| 2 | `test/link_download_host_test.dart` (host choice, saved choice, independence from the host that plays, *Download on* routing). `test/link_download_jobs_test.dart` (parsing, deltas, flat fallback, actions and their op paths, hidden jobs, giving the stream back). The `job` reply in `test/link_downloads_test.dart`. Settings picker in `test/link_settings_page_test.dart`. Every `test/link_*`: 1113 passed, 1 timing-flaky in untouched files. | Full `flutter test`; a real host. |
| 3 | `test/link_server_downloads_test.dart`, Material and Mornye: no host, one host, two hosts, offline, reconnecting, actions by state, *Remove completed*, older host, job tracks with *In Library*, paste link, the segment. 205 tests in the touched suites pass. | A real NAS. |
| 4 | `test/link_download_to_host_test.dart`, 15 tests: track menu visibility, desktop menu, *Download all* tap vs long press, selection, 500 batches with a failure partway, artist URLs. 501 pass; 2 failures also fail on the base. | A device. |
| 5 | `test/link_download_completion_test.dart`: once-only finishes, retries, partial vs total failure, restart, cap, per host, rescan vs `catalog.changed`, notification vs snackbar vs switch off, songs passed to the saver. `test/link_phone_receiver_test.dart` adds `saveFrom` from a second host. | A device; the Save offline button (problem 1). |

## Merge order

1. **mornyeapp/Mornye-Python#320** (Phase 1): independent, any time. Then
   **#319** (docs), which describes it.
2. **#1046** in the public `main` (already in the maintainer's private
   `main`, with #1093).
3. **Phase 2** (#6).
4. **Phases 3, 4 and 5** (#7, #9, #8), in any order, each rebased on Phase 2.
   Resolve the ARB conflicts (problem 5). Then the follow-ups for problems 1
   to 3.
5. **Phase 6** (#5) last. Check that the labels in `docs/server_downloads.md`
   and the CHANGELOG still match, and add the final PR numbers.

## Translations

`crowdin.yml` uploads `app_en.arb` only and downloads every
`app_%locale%.arb`. Italian is therefore Crowdin's, and an Italian string
written by hand in `app_it.arb` is not uploaded. The next Crowdin export, such
as mornyeapp/Mornye#793, can replace it. Upload the Italian of these phases to
Crowdin (`crowdin upload translations -l it`, or by hand) when they merge.
`crowdin.yml` itself needs no change.

New keys, all with Italian:

| Phase | Keys |
| --- | --- |
| 2 | `linkDownloadHostTitle` (Server for downloads / Server per i download), `linkDownloadHostAutomatic`, `linkDownloadHostAutomaticOption`, `linkDownloadHostAutomaticHint`, `linkDownloadHostSheetSubtitle` |
| 3 | 26 `serverDownloads*` keys (This device / Questo dispositivo, Server, Change server / Cambia server, Remove completed / Rimuovi completati, Paste link / Incolla link, …) |
| 4 | `linkDownloadDestinationTitle` (Download to / Scarica su), `linkDownloadDestinationThisDevice`, `linkDownloadDiscographyOnHost` |
| 5 | `linkServerDownloadDone`, `linkServerDownloadPartial`, `linkServerDownloadFailed`, `linkServerDownloadSaveNothing`, `linkServerDownloadNoticesTitle` (Server download alerts / Avvisi dei download sul server), `linkServerDownloadNoticesSubtitle` |

Existing keys the phases show, still English (or missing) in Italian:

| Key | English | Proposed Italian |
| --- | --- | --- |
| `linkDownloadOnDesktop` (menus and the destination sheet) | Download on {name} | Scarica su {name} |
| `linkDownloadQueuedOnDesktop` (Phase 4 snackbar) | Queued {count} tracks on {name} | {count} brani in coda su {name} |
| `linkDesktopDownloads` (Devices sheet) | Downloads on {name} | Download su {name} |
| `linkDownloadStatusQueued/Downloading/Done/Failed` (job tracks) | Waiting, Downloading, Done, Failed | In attesa, Download in corso, Fatto, Non riuscito |
| `linkConnectionConnected` (host header) | Connected | Connesso |
| `libraryInLibrary` (badge) | In Library | In libreria |
| `linkTransferPhoneView` (Phase 4 *View*) | View | Mostra |
| `linkSettingsTitle` | Mornye on other devices | Mornye su altri dispositivi (today an old English text) |
| `offlineSave` | Save offline | Salva offline (missing) |

Other findings:

- **Cancel reads "Cancella" in Italian.** The job's Cancel button uses
  `actionCancel`, whose Italian *Cancella* means "delete". For stopping a
  download, *Annulla* fits better, matching `serverDownloadsStatusCancelled`
  (*Annullato*). Either give the job button its own key, or change
  `actionCancel` in Crowdin after checking its other uses.
- **The same English under several keys**: *This device* (Phase 3 and Phase
  4), *Download on {name}* (`serverDownloadsPasteLinkTitle` and
  `linkDownloadOnDesktop`), *Already there* (`serverDownloadsTrackSkipped`
  and `linkTransfersSongAlreadyThere`). Each is translated separately in
  Crowdin.
- **Four prefixes**: `linkDownloadHost*` (2), `serverDownloads*` (3),
  `linkDownload*` (4), `linkServerDownload*` (5). Harmless; listed so
  translators can find them.
- **Feature name**: the docs use *Downloads on a server* (Italian *Download
  sul server*); the CHANGELOG entry title is *Download on your server*.

## Manual tests on a device

- [ ] **Pair a NAS**: Mornye for Python in Docker with `--web` and
  `MORNYE_LINK=1`; pair by LAN address with the PIN; *This device | Server*
  appears in Downloads.
- [ ] **One host**: send a song from its menu, an album with a long press on
  *Download all*, three songs from a selection and an artist's discography.
  Each becomes a job with "n of m tracks" and *Now: …*. Pause, Resume, Cancel
  and Retry each work, and Cancel reads right in Italian.
- [ ] **Over 500 songs**: select more than 500 in the Library; the snackbar
  counts them all and the server shows several jobs.
- [ ] **Two hosts** (NAS and a Mac): *Server for downloads* appears. Choose
  the NAS, move playback to the Mac in Devices, and new downloads still go to
  the NAS; *Change server* switches the section.
- [ ] **Old host**: a Mornye for Python without `downloads.jobs`, or the
  desktop app. The flat list is grouped by request, with no buttons, the
  *Update Mornye on <host>* note, and no alerts. Downloads still queue.
- [ ] **Offline**: stop the container. The header says *Offline* and the
  buttons do nothing. Start it again: the queue comes back without
  duplicates, and the jobs that finished meanwhile alert once.
- [ ] **Multi-user**: with `--web-multiuser`, jobs of another account are not
  listed.
- [ ] **End of a job**: the songs appear in the server's library on the phone
  without a manual rescan. The alert names the host: a snackbar in the app,
  a notification in the background, nothing with *Server download alerts*
  off. *Save to this phone* copies the songs; with #1093, check the server
  log for the direct download.
- [ ] **Devices sheet** (problem 2): with a `downloads.jobs` host, check
  whether its short download list still updates.
- [ ] **Remove completed** hides finished jobs on this phone only; the web
  page still lists them.
- [ ] Repeat the visible checks in Italian.
