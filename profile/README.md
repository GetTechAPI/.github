<div align="center">
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="../assets/gta-logo-dark.png">
      <img src="../assets/gta-logo-light.png" width="560" alt="GTA, Get Tech API Foundation">
    </picture>
  </p>
  <br>

  **Open data for every device.**

  Free, structured and versioned device specifications: **227,283 records** in **16 collections**, served as a static REST API that anyone can query without a key.<br>
  Last release: **[data-2026.12.16](https://github.com/GetTechAPI/TechAPI/releases/tag/data-2026.12.16)**.

  [Website](https://gettechapi.github.io) · [API](https://gettechapi.github.io/TechAPI/) · [Dataset](https://github.com/GetTechAPI/TechAPI) · [Releases](https://github.com/GetTechAPI/TechAPI/releases) · [Contributing](https://github.com/GetTechAPI/.github/blob/main/CONTRIBUTING.md)
</div>

---

### Use it in 30 seconds

No key and no sign-up. Every record is a JSON file at a stable URL:

```sh
curl https://gettechapi.github.io/TechAPI/v1/cpus/core-i9-14900k/index.json
```

```json
{
  "slug": "core-i9-14900k",
  "name": "Intel Core i9-14900K",
  "cores": 24,
  "threads": 32,
  "boost_clock_ghz": 6.0,
  "verified": true,
  "source_urls": ["https://ark.intel.com/..."]
}
```

Swap `cpus` for any collection and the slug for any record. To find a slug, fetch `v1/<collection>/search.json`: one compact row per record. `https://gettechapi.github.io/TechAPI/v1/index.json` lists every collection and its size. Please cache what you fetch.

### One record, one file.

Every record is plain JSON with at least one cited source, checked by a validator before it lands. The sixteen collections are `brands`, `socs`, `cpus`, `gpus`, `sockets`, `chipsets`, `smartphones`, `tablets`, `laptops`, `watches`, `pdas`, `monitors`, `device-catalog`, `software`, `websites` and `standards`.

### What we maintain

| Repository | Role | Site |
| --- | --- | --- |
| **[TechAPI](https://github.com/GetTechAPI/TechAPI)** | The dataset and the public site with the generated API | [API](https://gettechapi.github.io/TechAPI/) |
| **[TechEngine](https://github.com/GetTechAPI/TechEngine)** | The engine: validator, API server, static API generator, collectors and verification | |
| **[TechMachine](https://github.com/GetTechAPI/TechMachine)** | The repository health check and the scaffolder for new satellite repositories | |
| **[game-catalog](https://github.com/GetTechAPI/game-catalog)** | Satellite data: video game records, split out of TechAPI | [Site](https://gettechapi.github.io/game-catalog/) |
| **[cpu&#8209;engineering&#8209;samples](https://github.com/GetTechAPI/cpu-engineering-samples)** | Satellite data: engineering-sample CPUs, kept apart from retail CPUs | [Site](https://gettechapi.github.io/cpu-engineering-samples/) |
| **[.github](https://github.com/GetTechAPI/.github)** | This profile and the files every repository shares: issue forms, labels, community files | |
| **[GetTechAPI.github.io](https://github.com/GetTechAPI/GetTechAPI.github.io)** | The organisation homepage | [Site](https://gettechapi.github.io) |

```text
TechAPI      --pins-->          TechEngine (git submodule: validates the data, builds the API)
TechAPI site <--summary.json--  game-catalog, cpu-engineering-samples (own validator and Pages site)
TechMachine  --checks-->        the other repositories (workflow runs, secrets, endpoints)
TechMachine  --scaffolds-->     new satellite data repositories
.github      --shares-->        contributing guide, issue forms, labels, community files
```

### Releases

Data releases are tagged `data-YYYY.MM.DD` and announced on [TechAPI's Releases page](https://github.com/GetTechAPI/TechAPI/releases), with what was added, removed and corrected. Watch the repository and choose **Releases only** to be told about each one.

| Repository | Latest release |
| --- | --- |
| TechAPI | [data-2026.12.16](https://github.com/GetTechAPI/TechAPI/releases/tag/data-2026.12.16) (earlier: data-2026.12.15, data-2026.12.11) |
| game-catalog | [data-2026.12.16](https://github.com/GetTechAPI/game-catalog/releases/tag/data-2026.12.16) |
| cpu-engineering-samples | [data-2026.12.16](https://github.com/GetTechAPI/cpu-engineering-samples/releases/tag/data-2026.12.16) |
| TechEngine | [v1.0.0](https://github.com/GetTechAPI/TechEngine/releases/tag/v1.0.0) |
| TechMachine | [v0.1.0](https://github.com/GetTechAPI/TechMachine/releases/tag/v0.1.0) |

### Take part

- **A wrong value?** Open a [data correction](https://github.com/GetTechAPI/TechAPI/issues/new?template=data_correction.yml) with a source.
- **Something missing?** Open a [data addition](https://github.com/GetTechAPI/TechAPI/issues/new?template=data_addition.yml).
- **A question?** Ask in [Discussions](https://github.com/GetTechAPI/TechAPI/discussions).
- **Want to fix it yourself?** Read the [contributing guide](https://github.com/GetTechAPI/.github/blob/main/CONTRIBUTING.md); it walks through fixing one wrong spec.

The dataset is in maintenance: it changes when a new product appears or an error is reported. To report a vulnerability, read the [security policy](https://github.com/GetTechAPI/.github/blob/main/SECURITY.md). Everyone taking part follows the [code of conduct](https://github.com/GetTechAPI/.github/blob/main/CODE_OF_CONDUCT.md).

---

<sub>Data is CC BY-SA 4.0; code is MIT. Each repository's README has the exact terms and the attribution line.</sub>
