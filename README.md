# Raw logs: Distributing MASPY Agents Across Machines

Raw logs and summaries behind the measurements reported in the paper
*Distributing MASPY Agents Across Machines with a Routing Channel and a
Replicated Environment* (G. T. S. Abreu, G. V. Alves, A. P. Borges, UTFPR).

Each folder is one campaign:

- `resumo/`: the summary tables (CSV, JSON, XLSX) the paper's numbers come from;
- `brutos.tar.zst`: the raw files of every run of that campaign.

| Folder | Paper section | Runs | Content |
|---|---|---:|---|
| `equivalencia-20261130-221851` | 4.2 Equivalence | 60 | intersection, seeds 1 to 30, single process and 7 nodes on three machines; telemetry per node |
| `exemplos-20261201-225913` | 4.2 Unmodified examples | 13 examples | the 13 terminating MASPY examples, single process and three nodes; output and telemetry per node |
| `mercado-100nos-20261118-141344` | 4.2 Market invariants | 1 | market with 12 sellers and 88 buyers (100 nodes); telemetry per node |
| `transportes-20261130-205437` | 4.3 Transports | 180 | market over HTTP and XMPP, 9, 30 and 60 nodes, 30 seeds each; telemetry per node |
| `janela-20261130-215609` | 4.3 Coordination window | 90 | intersection, 5 vehicles, conditions M1, D1 and D3, 30 runs each |
| `speedup-20261202-105551` | 4.3 Speedup | 40 | 60 CPU-bound tasks, single process and 1, 3 and 6 nodes, 10 runs each |
| `plataformas-20261202` | 4.3 Comparison with other platforms | 5 per measure | MASPY, SPADE, JaCaMo and SARL: examples, scale (10 to 5,000 agents) and two processes |

## Reading the files

Extract a campaign with:

```
tar --zstd -xf brutos.tar.zst
```

Paths inside the archives mirror the project tree (`mercado_distribuido/telemetry-runs/<run>/`,
`cruzamento_distribuido/telemetry-runs/<run>/`, and so on). Run folders are named by start
time (`YYYYMMDD-HHMMSS`), the same id that appears in the `corrida` columns of the summaries.

Telemetry files (`noN.jsonl`) have one JSON object per line: messages sent and received,
replica updates, heartbeats and resource samples, each with the wall-clock time (`ts`) and a
Lamport clock (`lc`). `view.html` is the viewer generated for the run.

## Anonymization

Before publishing, local paths were replaced by `<repo>` or `<home>`, private IP addresses by
`<homelab-ip>` and the local user name by `<user>`. The XMPP broker database (`broker.db`) was
left out. Nothing else was changed.

## License

The data in this repository is released under the
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
license (CC BY 4.0); see `LICENSE`. When using it, cite the paper above.
