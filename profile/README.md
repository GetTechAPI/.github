<div align="center">
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="../assets/gta-logo-dark.png">
      <img src="../assets/gta-logo-light.png" width="560" alt="GTA, Get Tech API Foundation">
    </picture>
  </p>
  <br>

  **Open data for every device.**

  Free, structured and versioned device specifications, served as a static REST API that anyone can query without a key.

  [Website](https://gettechapi.github.io) · [API](https://gettechapi.github.io/TechAPI/) · [Dataset](https://github.com/GetTechAPI/TechAPI) · [Contributing](https://github.com/GetTechAPI/.github/blob/main/CONTRIBUTING.md)
</div>

---

### One record, one file.

Every record is plain JSON with at least one cited source, checked by a validator before it lands. After the 2026-12-11 release the dataset holds **227,156 records**, of which **105,099 (46.3%)** are verified.

They are split into fifteen collections: `cpu`, `gpu`, `soc`, `socket`, `chipset`, `smartphone`, `tablet`, `laptop`, `watch`, `pda`, `monitor`, `brand`, `software`, `website` and `device_catalog`.

### What we maintain

| Repository | Role | Branch |
| --- | --- | --- |
| **[TechAPI](https://github.com/GetTechAPI/TechAPI)** | The dataset and the public site with the generated API | `develop` |
| **[TechEngine](https://github.com/GetTechAPI/TechEngine)** | The engine: validator, API server, static API generator, collectors and verification | `main` |
| **[TechMachine](https://github.com/GetTechAPI/TechMachine)** | The repository health check and the scaffolder for new satellite repositories | `develop` |
| **[game-catalog](https://github.com/GetTechAPI/game-catalog)** | Satellite data: video game records, split out of TechAPI | `develop` |
| **[cpu&#8209;engineering&#8209;samples](https://github.com/GetTechAPI/cpu-engineering-samples)** | Satellite data: engineering-sample CPUs, kept apart from retail CPUs | `develop` |
| **[.github](https://github.com/GetTechAPI/.github)** | This profile and the community files every repository shares | `main` |
| **[GetTechAPI.github.io](https://github.com/GetTechAPI/GetTechAPI.github.io)** | The organisation homepage at [gettechapi.github.io](https://gettechapi.github.io) | `main` |

```text
TechAPI      --pins-->          TechEngine (git submodule: validates the data, builds the API)
TechAPI site <--summary.json--  game-catalog, cpu-engineering-samples (own validator and Pages site)
TechMachine  --checks-->        the other repositories (workflow runs, secrets, endpoints)
TechMachine  --scaffolds-->     new satellite data repositories
.github      --shares-->        contributing guide, default issue and PR templates
```

### In maintenance

The dataset changes when a new product appears or an error is reported. Found a wrong or missing record? Open an issue with the **[TechAPI issue forms](https://github.com/GetTechAPI/TechAPI/issues/new/choose)**. To report a vulnerability, read the **[security policy](https://github.com/GetTechAPI/.github/blob/main/SECURITY.md)**.

---

<sub>Data is CC BY-SA 4.0; code is MIT. Each repository's README has the exact terms and the attribution line.</sub>
