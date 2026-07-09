# STACK_PYTHON — технологический канон Python-проектов

Обязательный набор инструментов для всех Python-проектов команды. Применяется на каждом новом проекте, фиксируется в `pyproject.toml` и pre-commit.

## Ядро (всегда)

```
ruff                      # линтинг + форматирование
pyright                   # типизация
bandit                    # безопасность кода
detect-secrets            # защита от утечки секретов
pip-audit                 # CVE в зависимостях
pytest-cov                # тесты + покрытие
coverage[toml]            # конфиг из pyproject.toml
pre-commit                # автоматизация
structlog                 # логирование
```

## По необходимости

```
hypothesis                # если парсинг, расчёты, финансы
deepchecks                # если ML/OCR/анализ данных
py-spy                    # если нужна оптимизация
python-semantic-release   # если публикуешь пакет или нужны версии
```

## Категории тестов

См. `TESTING.md`.
