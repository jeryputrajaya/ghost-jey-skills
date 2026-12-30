# GHOST JEY — Skill Collection Backup

A complete backup of the 205 custom skills installed for **GHOST JEY**, the personal AI assistant of [Jery Putra Jaya](https://github.com/jeryputrajaya), backed up on 2026-12-30.

## Contents

- `semua-skill-ghost-jey.zip` — all 205 skills (234 MB), ready to restore into `~/workspace/custom-skills/`
- `DAFTAR-SKILL.md` — full index of every skill with its description

## Highlights

- **Video & film**: AI video generation, animated shorts, cinematic scenes, storyboard direction, film-sejarah (historical films), dance/depth motion cloning, HyperFrames, Remotion-style motion work
- **Portfolio & engineering**: portfolio project builds, safe external tool installation, Matt Pocock engineering skills (TDD, code review, architecture, grilling), Vercel agent skills
- **Design**: 67 design styles, GSAP, Lottie, Hallmark
- **Research & writing**: AI research skills, humanize text, explainer styles, daily briefing
- **Catalogs**: Awesome Muse Skills (3,494 SKILL.md files), awesome video catalog

## Restore

```sh
unzip semua-skill-ghost-jey.zip -d ~/workspace/
```

Skills land in `custom-skills/`, one folder per skill, each with its own `SKILL.md`.

## Notes

- Third-party skills keep their original licenses inside each folder.
- Scripts from external repositories are never run during installation; they are read first and only used with the owner's approval.

The ZIP is split into three parts for GitHub's file-size limit. Rejoin before unzipping:

```sh
cat semua-skill-ghost-jey.zip.part-* > semua-skill-ghost-jey.zip
```
