<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/ariane-dark.svg">
    <img src="logo/ariane-light.svg" alt="Ariane" width="120">
  </picture>
</p>

# Ariane

**Production tracking for animation and VFX studios, and the pipeline
kit that brings it into every software.**

Ariane follows a production from the first sequence to the last
delivery: projects, shots, assets, tasks, versions, reviews, schedules.
Its schema is data, not code: each studio describes its own types,
fields and statuses, without a line of code.

## The tracker

- **A REST API** for everything the web front does, an **event stream**
  and **webhooks**: studio tools and daemons react to every change.
- **A web front** to follow the production, its tasks and schedules.
- **Reviews**: versions with their frames and their movie, web films
  converted on the server, playlists played in the browser or in a
  review player.
- **Permissions**, unique and required fields kept by the database.

## The pipeline kit

Around it, Python libraries take Ariane where artists work:

- **A client** for its API: read and write records, upload versions,
  follow events.
- **Path templates**: folders and file names defined once, paths built
  from fields and fields read back from paths.
- **The kit**: one configuration per project (roots, templates, folder
  schema), a context for each task, **engines** that run it inside the
  software of the studio (3D, compositing, photogrammetry, image
  editing, review players, the command line) and **apps** that bring the
  tools, the same in each of them:
  - **info**: where you are, the context, its folder, the versions;
  - **workfiles**: browse the tasks, open a scene, save its next
    version;
  - **publish**: collect what a scene has, check it, register it in
    Ariane;
  - **review**: browse the playlists and the versions, play them,
    compare them in the player.

## Principles

- **The studio decides.** Its types, its names, its folders, its hooks:
  Ariane gives the structure, never the nomenclature.
- **Open.** Everything Ariane does, its API does; everything the kit
  does, a hook can replace.
- **Plain files.** A configuration is a folder of TOML files, versioned
  with the studio's code.

## Made with Claude

Ariane is co-developed with Claude (Claude Opus 5.5,
`claude-opus-5-5`), Anthropic's model, through Claude Code: the
tracker, the kit, its engines and its apps.

🚧 Ariane is in active development. The repositories will open soon.
