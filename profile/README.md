<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo-light.svg" width="300" alt="Plyline logo: three threads spiral inward along a tilted disk and wind onto a ball of yarn at its center">
  </picture>
</p>

# Plyline

Run several AI agents on the same repo without them breaking each other's code.

Each agent works on its own branch. When a task is done, Plyline merges it into `plyline/beta` and runs your tests on the result, one task at a time. If the tests fail, the task goes back to its agent to fix, and `plyline/beta` stays as it was. You review the combined result once.

<p align="center">
  <a href="https://github.com/plyline-flow/Plyline">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/plyline-flow/Plyline/main/docs/example-dark.svg">
      <img src="https://raw.githubusercontent.com/plyline-flow/Plyline/main/docs/example-light.svg" width="720" alt="Agents A, B and C work at the same time. Each finished task is merged and tested automatically, one at a time. A passes. B still calls getUser(), which A renamed, so its tests fail and it goes back to its agent. C passes in the meantime. B's agent fixes the call and B passes. You review all three once.">
    </picture>
  </a>
</p>

It needs only git and Python: no GitHub or GitLab, no CI and no service to run.

```bash
uv tool install plyline    # or: pipx install plyline
```

Setup and docs: [plyline-flow/Plyline](https://github.com/plyline-flow/Plyline)
