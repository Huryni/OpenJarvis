# Histórico git antes do fork

Resumo feito em 2026-11-28, no `main` em `9c03f6c9` (2026-11-28).

- **1.401 commits** de 2026-03-12 ("init commit") até 2026-11-28. Pico em 2026-03 (478 commits, lançamento v1.0.0); depois entre 64 e 148 por mês.
- **387 tags**; as mais recentes no formato `v1.0.5.devNNNN` (geradas automaticamente pelo `autotag.yml`).
- **Quem mais commita:** Jon Saad-Falcon (506), github-actions[bot] (232, sobretudo "chore: update clone traffic data"), Elliot Slusky (117), krypticmouse (87), dependabot (42), Robby Manihani (34), seguidos de vários contribuidores de Stanford.
- **Padrão de mensagens:** Conventional Commits (`fix(scope): …`, `feat(scope): …`, `chore: …`) com número do PR do upstream `(#NNNN)`.
- **Fase atual (2026-11):** muitas correções de segurança (allowlists de sistema de arquivos, `shell_exec`), encoding UTF-8 no Windows, fala/TTS, motores de nuvem (OpenRouter, NIM) e UI do desktop.
- **Branches remotas no upstream:** cerca de 28 (dependabot, `andrew/*` sobre orquestrador SFT, `elliot/*` sobre assinatura Windows, `copilot/*`, `fix/*`). O fork copiou só o `main`.
