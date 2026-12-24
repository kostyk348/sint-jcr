# BEAUTY.md — что осталось за владельцем

Аудит (`repo_polish_audit.py`, прогон 14.10.2026) по этому репозиторию:

```
sint-jcr   ★1  2026-09-12 → нет тем; нет CHANGELOG.md; нет CI; нет ни одного релиза/тега
```

У воркера нет задачи ставить GitHub-метаданные, теги и релизы. Ниже — только то, чего не сделать
из репозитория. Запускать после публикации локального коммита из этой ветки.

## 1. CI (в этом коммите добавлен впервые)

Проверка, что прогонять есть что (выполнено локально на чистом клоне):

```
cd core     && python -m unittest discover -s tests   → Ran 117 tests … OK
cd harness  && node --test directives.test.ts          → tests 13, pass 13, fail 0
```

`.github/workflows/ci.yml` в этом коммите гоняет ровно эти две команды:
`core` на Python 3.11 / 3.12 / 3.13 (ядро stdlib-only, зависимостей нет — Python 3.9 не подходит,
`requires-python = ">=3.11"`, локально на 3.9 тесты падают на синтаксисе) и `harness` на Node 24.

Тег/релиз предлагать только после того, как этот workflow отработал зелёным на main.

## 2. Первый релиз / тег

```bash
# после пуша и зелёного CI на main:
git tag -a v0.1.0 -m "v0.1.0 — JCR harness phases 0–4: hash-chained bus, libido ledger, character ledger, artifact Shadow, arbiter + enantiodromia, Shapley credit"
git push origin v0.1.0
gh release create v0.1.0 --title "v0.1.0" --notes-file CHANGELOG.md
```

`CHANGELOG.md` в этом коммите уже в формате Keep a Changelog — годится как notes-file.
Перед тегом стоит обновить в README строку про статус (сейчас в разных местах «design phase —
no runtime code yet» и «phases 0–4 running») и цифру «~60% слоёв реализованы» — это содержательные
утверждения, их правку оставляю владельцу.

## 3. Метаданные (описание, темы)

Описание есть, темы пустые:

```
desc: "SINT-JCR — Jungian Cognitive Runtime: daemon harness with a libido memory field, psychoid
       telemetry, game-theoretic arbiter, and continuous synchronicity monitor. Design spec +
       24-server ecosystem catalog."
topics: []
```

Готовая команда:

```bash
gh repo edit kostyk348/sint-jcr \
  --description "Jungian Cognitive Runtime (JCR): a long-lived agent harness — hash-chained event bus, libido memory field, character ledger, artifact Shadow with costly signaling, Nash arbiter. Design spec + 24-server MCP catalog. MITPA-1.2." \
  --add-topic agent-architecture \
  --add-topic cognitive-architecture \
  --add-topic mcp \
  --add-topic llm-agents \
  --add-topic harness \
  --add-topic game-theory \
  --add-topic python \
  --add-topic typescript
```
