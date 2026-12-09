# Downloads on a server

Mornye can start downloads on a Mornye server at home, such as Mornye for
Python on a NAS, instead of on the phone. The server downloads into its own
library while the phone follows the queue, and the songs show up in the
server's library when they are done. It works from a phone, a tablet or a
computer paired with the server over Mornye Link.

No address, account or token has to be entered for it: the phone uses the
pairing it already has with the server (a pinned certificate and a key per
device).

## 1. Run Mornye on the NAS with Link on

The download queue a phone can use runs in Mornye for Python's `--web` mode,
the one meant for servers without a screen. Start it with Mornye Link on:

```yaml
services:
  mornye:
    image: ghcr.io/mornyeapp/mornye-python:latest
    command: ["--web", "--host", "0.0.0.0", "--port", "8000"]
    ports:
      - "8000:8000"
      - "47710:47710/tcp"   # Mornye Link, for the phone
    shm_size: "1gb"
    environment:
      MORNYE_REGISTRIES: "https://example.com/my-registry.json"
      MORNYE_WEB_TOKEN: "a-long-random-string"
      MORNYE_LINK: "1"
      MORNYE_LINK_PORT: "47710"
      MORNYE_DOWNLOAD_DIR: /app/downloads
      MORNYE_DATA_DIR: /home/mornye/.mornye
    volumes:
      - /srv/music/downloads:/app/downloads
      - /srv/mornye/data:/home/mornye/.mornye
    restart: unless-stopped
```

- `MORNYE_REGISTRIES` is required: without an extension registry the server
  has nothing to download with.
- `MORNYE_DOWNLOAD_DIR` must be a mounted folder, or downloads disappear when
  the container is recreated. It is also scanned into the library the phone
  sees.
- Keep `MORNYE_DATA_DIR` mounted: it holds the Link identity and the paired
  phones. Losing it means pairing again.
- In `--web-multiuser`, set `MORNYE_LINK_ACCOUNT` to the account whose
  library and downloads the phones should use. The phone sees and controls
  that account's downloads only.

The full list of variables, the Portainer file and the setup without Docker
are in Mornye for Python's guide:
[Docker & headless automation](https://github.com/mornyeapp/Mornye-Python/blob/main/docs/guide/docker.md)
and
[Mornye Link on a server](https://github.com/mornyeapp/Mornye-Python/blob/main/docs/guide/link-server.md).

The Mornye desktop app can also run downloads for a phone, but the job queue
with progress and controls described below needs a Mornye for Python server.

## 2. Pair the phone with the server

1. On the server, open a pairing window:

   ```bash
   docker exec <container> mornye link pair
   ```

   It prints a PIN, the certificate code and the server's addresses.
2. In Mornye, open **Settings → Mornye on other devices** and choose **Add
   computer**. Docker's network does not pass on discovery, so enter the
   server's LAN address if it is not listed.
3. Check that the certificate code matches the one the server printed, then
   enter the PIN. When the server allows pairing without a PIN, approve the
   request there instead.

Away from home, the phone reaches the server through its public address once
one is set under the paired server (**Public address**). See the Mornye for
Python guide for the port forwarding it needs.

## 3. Pick the server for downloads

With one paired computer that can download, it runs every download and there
is nothing to choose.

With several (a NAS and a Mac, for example), Mornye picks one this way:

1. the one chosen under **Settings → Mornye on other devices → Server for
   downloads**, while it is still paired;
2. else the computer that is playing, if it can download;
3. else the first paired computer that can download.

Choose the NAS there once and downloads stay on it, whatever device plays.
Moving the music to another computer in **Devices** does not move the
downloads. **Server for downloads** shows only when at least two paired
computers can download.

## 4. Follow the queue: This device | Server

The Downloads queue gets a **This device | Server** switch when a server for
downloads is paired. **This device** is the phone's own queue, as before.
**Server** shows the server's:

- **The server** at the top: its name and whether it is connected,
  reconnecting or offline. With several servers, tap it to switch; with none
  paired, it leads to pairing.
- **Jobs**: each album, playlist or set of songs sent from the phone is one
  job, with its cover, title, progress such as "7 of 12", the song
  downloading and a progress bar. A failed job shows why.
- **Pause, Resume, Cancel, Retry** from a job's menu or by swiping it.
  Pausing lets the songs already downloading finish and starts no more;
  Retry runs a failed or cancelled job again and skips the songs already on
  the server. Tap a job to see its songs and how each one ended: downloaded,
  already there, or not found.
- **Remove completed** hides finished jobs in the app on this phone. They
  stay in the server's own history.
- **Paste link**: send an album, playlist, artist or song link for the server
  to download.
- **Search to download**: opens Mornye's search; the album and playlist pages
  it leads to offer the download on the server.
- Songs the library already has are marked **In library**, in a job and in
  search.

The **Devices** sheet still shows the latest downloads of the server, with
**Show all** leading here.

## 5. Download on the server from anywhere

Wherever Mornye offers a download, the server for downloads is offered too,
by name, as **Download on NAS** (with the server's own name):

- in a song's menu;
- in the header of an album or playlist: **Download all** asks for *This
  device* or the server;
- with several songs selected in an album, a playlist or search: the
  selection bar sends only the chosen songs;
- on an artist's page: **Download discography on** the server;
- when a link is shared to Mornye from another app.

The phone sends the songs' details (title, artists, album, ISRC and so on),
not files: the server looks them up and downloads them with its own
extensions and quality settings.

## 6. When a job finishes

- The server scans the new files and the phone's view of the server's
  library refreshes, so the songs can be played over Link right away.
- The phone can show a notification such as "12 songs downloaded on NAS".
- **Save offline** in a finished job copies its songs to the phone. When the
  server offers it, the phone downloads each file straight from the server
  that holds the library, instead of through the computer it is paired with,
  and falls back to the usual way if that fails. (Needs
  [mornyeapp/Mornye#1093](https://github.com/mornyeapp/Mornye/pull/1093)
  and, on the server, *Serve this library to phones*.)

## Limits

- One request sends at most 500 songs; the server refuses a larger one. Send
  bigger selections in parts.
- The phone lists the 100 most recent jobs.
- A server without the job queue (an older Mornye for Python, or the Mornye
  desktop app) still takes downloads, but shows them as a flat list of songs
  marked Waiting, Downloading, Done or Failed, without pause, resume, cancel
  or retry. Update the server to get them. Every part of this page checks
  what the server announces, so nothing breaks with an older one.
- A phone paired as a host keeps no download queue for other phones.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| No **Server** switch in Downloads | No paired computer announces downloads. The server must run `--web` with `MORNYE_LINK=1`; check **Settings → Mornye on other devices**. |
| The server is not found when pairing | Docker's bridge network does not pass discovery. Enter the LAN address and port 47710, or use `network_mode: host` on Linux. |
| Downloads go to the wrong computer | Choose it under **Server for downloads**. |
| Jobs show no progress and no buttons | The server is older than the job queue. Update Mornye for Python. |
| Every job fails at once | The server has no extension registry (`MORNYE_REGISTRIES`) or no provider for those songs. Its web page shows the error. |
| "Too many tracks in one request" | More than 500 songs were sent at once. Send them in parts. |
| Pause or Retry says the job is not found | The job belongs to another account on a multi-user server, or it is gone from the server. |
| Finished songs do not appear in the library | The download folder must be inside the scanned folders (`MORNYE_DOWNLOAD_DIR` always is). Scans run at most every 30 seconds. |
| The server shows *offline* | The phone cannot reach it: check the network, or set a public address for use away from home. |

See also: [Network storage](../NETWORK_STORAGE.md) for playing and
downloading to SMB and WebDAV folders directly from the phone.
