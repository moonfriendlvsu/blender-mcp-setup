# Blender + MCP: проверенная связка

Инструкция, как подключить к ИИ-агенту два коннектора Blender и навыки к ним, плюс исправление зависания на Windows.
Самих коннекторов и навыков здесь нет: это чужие проекты, ставьте их с их страниц.

*English: a setup guide for using two Blender MCP servers together, with links to skills and a small Windows fix. The servers and skills are third-party projects and are not included.*

## Установка через агента

Вставьте в Claude Code или Codex:

```text
Скачай https://github.com/moonfriendlvsu/blender-mcp-setup и установи по README.
Коннекторы blender-rs и официальный blender_mcp, а также навыки возьми со страниц авторов по ссылкам из README. Патч применяй, только если проходит git apply --check.
Подключи только для папки, где я работаю с этой программой: спроси, какая. Ничего существующего не затирай, перед правкой настроек сделай копию.
В конце проверь, что коннектор отвечает, и напиши, что мне нужно сделать руками.
```

Поставить сразу все коннекторы (SketchUp, AutoCAD, 3ds Max, Blender, Revit): [INSTALL_ALL.md](https://github.com/moonfriendlvsu/sketchup-mcp/blob/main/INSTALL_ALL.md).

## Что поставить

| Что | Откуда | Лицензия |
|---|---|---|
| `blender-rs`, основной | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Apache-2.0 |
| `blender`, официальный | [projects.blender.org/lab/blender_mcp](https://projects.blender.org/lab/blender_mcp) | GPL-3.0 |
| 90+ навыков по стилям, жанрам и этапам | [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | MIT |
| Технические навыки для Blender 5.x | [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | MIT |

Навыки кладите в `.claude/skills` (Claude) или `.agents/skills` (Codex) папки, где работаете с Blender, а не в общие: их много, и в других проектах они мешают.

## Настройка

1. Скопируйте `mcp.example.json` в свою папку как `.mcp.json` и подставьте пути.
2. Скопируйте `AGENTS.example.md` в `CLAUDE.md` или `AGENTS.md`: там правила, какой коннектор когда использовать.
3. numpy отдельно не нужен: он уже есть внутри Blender.

## Исправление для Windows

Официальный коннектор мог зависнуть, когда запускал Blender в фоне: новый процесс наследовал занятый канал ввода. Исправление — одна строка:

```powershell
git -C "C:/path/to/blender_mcp" apply "C:/path/to/blender-mcp-setup/patches/windows-stdin-hang.patch"
```

Патч сделан для версии от 29 сентября 2026 (`dbbf836`). Если он не применяется, проверьте, не исправлено ли это уже у авторов.

## Безопасность

Оба коннектора позволяют агенту выполнять код Python в Blender. Подключайте только агентов, которым доверяете.

Лицензия: патч — GPL-3.0, как у исходного проекта. Остальные файлы репозитория — MIT.
