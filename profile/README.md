<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo-light.svg" width="300" alt="Plyline logo: three threads spiral inward along a tilted disk and wind onto a ball of yarn at its center">
  </picture>
</p>

# Plyline

A collaboration flow for several AI agents developing in the same repo at once. Each agent opens its own PR, every change is tested together with what's already on `beta` before it merges, and a person promotes the version they tried to `main`.

It runs on GitHub's branch rules and auto-merge, plus a few Python scripts and a rules file that you copy into your repo. There is no service to install. GitLab works too, with some of the scripts.

The name comes from plying yarn. Each strand is spun on its own: an agent opens a draft PR. The strands are twisted together one turn at a time: each PR is tested on top of `beta` and merges. The finished yarn is wound off: a person approves a version for `main`.

Setup and docs: [plyline-flow/Plyline](https://github.com/plyline-flow/Plyline)
