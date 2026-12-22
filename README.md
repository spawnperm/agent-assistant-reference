# Assistant Agent — Референсный автономный агент

**Статус**: ✅ Активен | **Версия**: 0.1.0 | **Архитектура**: stdlib-only Python

## Назначение
Минималистичный референсный агент demonstrating tool-calling, memory persistence, и LLM integration без внешних зависимостей. Служит templates для создания специализированных агентов.

## Возможности
- **Calculator**: арифметические выражения через AST parser (без eval)
- **Python execution**: безопасный запуск кода с таймаутом (subprocess)  
- **Web search**: адаптер к любому OpenAI-compatible API
- **Memory store**: персистентное хранение фактов (JSON file-backed)
- **RuleBasedBrain**: детерминированный роутинг команд в инструменты
- **OpenAICompatBrain**: подключение к RouterAI/LM Studio/Ollama

## Архитектура
```
assistant_agent/
├── __init__.py      # Публичный API exports
├── agent.py         # Оркестрация: Brain Protocol + ToolRegistry
├── tools.py         # ToolRegistry, build_default_registry()
├── memory.py        # MemoryStore (remember/recall/forget)
├── llm.py           # OpenAICompatBrain adapter
├── cli.py           # REPL interface (/help, /calc, /run...)
└── __main__.py      # python -m assistant_agent entry point
```

## Быстрый старт
```bash
# Установка (из корня репо)
pip install -e .

# Запуск REPL
python3 -m assistant_agent

# Headless режим (одна команда)
python3 -m assistant_agent --headless "/calc 2*(3+4)"

# С LLM-бэкендом
export ROUTERAI_API_KEY="your-key"
python3 -m assistant_agent --llm openai-compat
```

## Контракты API
| Модуль | Публичные функции | Гарантия |
|--------|-------------------|----------|
| `tools.ToolRegistry` | `.register(name, func)`, `.call(name, **kwargs)` | Thread-safe; ToolError при отсутствии инструмента |
| `memory.MemoryStore` | `.remember(text)→id`, `.recall(query)→list`, `.forget(id)` | JSON persist; fuzzy matching |
| `llm.OpenAICompatBrain` | `.respond(message, registry)→str` | HTTP timeout 30s; fallback на RuleBasedBrain |

## Интеграция с metaverse
- Читает wiki/solutions перед выполнением сложных задач
- Записывает новые находки через wiki_core CLI после решения
- Health-check через `wiki-health --agent assistant-reference`

## Тесты
```bash
pytest tests/ -v          # 21 unittest
python3 demo.py           # Интерактивное демо
```

## Метрики
- **Тесты**: 21/21 проходят
- **Зависимости**: только stdlib (zero external deps runtime)
- **Размер кода**: ~500 строк Python
- **Время ответа**: <100ms (calculator), ~2s (LLM call)

---
*Reference implementation для agent ecosystem. Создано Claude (Anthropic) по запросу @spawnperm.*
