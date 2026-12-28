<h1 align="center">Rafał Wójciak</h1>

<p align="center"><strong>I run cloud infrastructure and hack music hardware.</strong></p>

<p align="center">
  AWS · Kubernetes · Terraform · Go · Ableton Push 3
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rafalwojciak"><img src="https://img.shields.io/badge/LinkedIn-rafalwojciak-111111?style=flat-square" alt="LinkedIn"></a>
  <a href="https://longw.co"><img src="https://img.shields.io/badge/Music-long_w-ff764d?style=flat-square&logo=soundcloud&logoColor=white" alt="My music as long w"></a>
</p>

---

I'm a DevOps engineer from Poland. I wrote PHP before I moved to infrastructure, so I still look at a pipeline the way the developers using it do. I'm also an AWS Certified Solutions Architect (Associate).

After hours I make music as **[long w](https://longw.co)**. The Ableton Push 3 Standalone turned out to be a Linux computer, and work and music have been mixed up ever since.

## Start here

| Project | What it does |
| --- | --- |
| **[Mixxx Mode](https://github.com/itsrave/push-mixxx-mode)** | Turns a Push 3 into a standalone DJ setup: up to four decks, waveforms on the Push screen, and playlists, hot cues and beatgrids imported from Rekordbox USB drives. |
| **[Random Preset](https://github.com/itsrave/push-random-preset)** | Shift + Add loads a random preset on the selected track. Shift + Swap loads a random drum kit. Good for when you've been staring at an empty set. |
| **[Screensaver](https://github.com/itsrave/push-hack-screensaver)** | Puts stars and rainbows on the Push screen and pads when you leave it alone. Touch anything and it's gone. |
| **[audio-toolbox](https://github.com/itsrave/audio-toolbox)** | Detects the BPM and key of a track. It's a small FastAPI service with a full platform around it: Terraform, EKS, Argo CD, and Prometheus, Grafana and Loki. |

The three Push projects install from the catalog in **[Push Hack](https://github.com/federico-pepe/ableton-push-hack)**, Federico Pepe's open source framework. I contribute there too, and wrote the first version of that on-device catalog.

## How I like to build

Infrastructure goes in code. The image that passed staging is the one that ships to production, with no rebuild in between. On the Push, every hack can be removed from the same catalog you installed it from.

---

**Listen:** [SoundCloud](https://soundcloud.com/longw) · [Bandcamp](https://longw.bandcamp.com) · [YouTube](https://www.youtube.com/@longwwastaken)

Something broken on your Push? Open an issue in the project's repo.
