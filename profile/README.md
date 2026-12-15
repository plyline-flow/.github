<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo-light.svg" width="96" alt="Moirai logo: a lowercase m drawn as two threads that join into one">
  </picture>
</p>

# Moirai

A collaboration flow for several AI agents working in the same GitHub repo at once. Each agent opens its own PR, every change is tested together with what's already on `beta` before it merges, and a person promotes the version they tried to `main`.

It runs on GitHub's branch rules and auto-merge, plus a few Python scripts and a rules file that you copy into your repo. There is no service to install.

The name comes from the three Fates of Greek myth. Clotho spins each thread: an agent opens a draft PR. Lachesis measures it: the PR is tested on top of `beta` and merges. Atropos cuts it: a person approves a version for `main`.

Setup and docs: [moirai-flow/Moirai](https://github.com/moirai-flow/Moirai)
