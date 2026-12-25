# miro-hackios-build

Temporary public build helpers for the REDMI K80 Pro (`miro`) HackiOS port
`fangliyan473-svg/hackios-redmi-k80Pro-miro` (public commit
`8bbfe39c66024675318ceac9502df96c8685d782`).

- `build-media.yml` rebuilds the three media components on a GitHub-hosted
  `macos-26` runner and uploads them as an artifact.
- `build-kernel.yml` rebuilds the XNU kernel (NO_WIFI=1 first pass) and uploads
  the Mach-O outputs and logs as artifacts.

No secrets, device data, Apple firmware or iOS files are stored in this repo.
The workflow downloads only the public source snapshot and clones the pinned
public upstream trees at run time. Artifacts are public to anyone with access
to this repository's Actions page.

Source and patch credits: iola1999/hackios-xnu-kernel (k90-port c810294),
iola1999/hackios-xnu-userland (481e41f), and fangliyan473-svg's miro snapshot.
