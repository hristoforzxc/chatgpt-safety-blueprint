# Источники

Материалы проверены **22 декабря 2026 года**. Сначала идут документы, которые прямо описывают ChatGPT или его защитные меры. После них идут материалы, помогающие разобраться в отдельных механизмах.

| Источник | Дата | Что взято из документа |
| --- | --- | --- |
| [GPT‑6.2 in ChatGPT System Card](https://deploymentsafety.openai.com/gpt-6-2-chatgpt) | 23 ноября 2026; приложение обновлено 14 декабря | Версия GPT‑6.2 для ChatGPT и утверждение о защитных мерах, сходных с Astra/Sol для указанных классов риска. |
| [GPT‑6.2 System Card](https://deploymentsafety.openai.com/gpt-6-2-astra-sol) | 17 ноября 2026; обновления указаны в карточке | Двухступенчатый монитор неправомерного использования, тематический классификатор, Safety Reasoner и классификаторы активаций для высокорисковых применений. |
| [Training activation classifiers for safety and alignment](https://openai.com/safety-alignment/training-activation-classifiers) | 2 ноября 2026 | Входные данные probe, оценка по токенам, обучение, порог, остановка потока, передача на проверку и ограничения переноса между моделями. |
| [Moderation guide](https://developers.openai.com/api/docs/guides/moderation) | Живая документация; проверена 22 декабря 2026 | `omni-moderation-latest`, текстовые и графические входы, категории, поля результата и проверка через API. |
| [Introducing gpt-oss-safeguard](https://openai.com/index/introducing-gpt-oss-safeguard) | 29 октября 2025 | Разница между обычным классификатором по размеченным примерам и проверкой с передаваемой при оценке политикой; возможная роль Safety Reasoner. |
| [Transparency & content moderation](https://openai.com/transparency-and-content-moderation) | Обновлено 27 октября 2026 | Сочетание автоматических средств и человеческого рассмотрения, виды возможных мер и апелляция. |
| [Helping ChatGPT better recognize context in sensitive conversations](https://openai.com/index/chatgpt-recognize-context-in-sensitive-conversations) | 14 мая 2026 | Контекст внутри и между переписками; ограниченное назначение safety summaries для острых рисков. |
| [OpenAI and Moonshot partner to introduce earlier interventions](https://openai.com/index/violence-interventions-in-chatgpt) | 9 декабря 2026 | Предупреждения, завершение отдельных переписок, временная пауза доступа и оговорки о пределах таких мер. |
| [Misalignment monitoring guide](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring) | Живая документация; проверена 22 декабря 2026 | Отдельное назначение мониторинга действий агента и оговорка: флаг сам по себе не доказывает нарушение. |

## Как читать эти ссылки

- `System Card` описывает конкретный выпуск и его оценку. Для вопроса «что заявлено для этой версии» она надёжнее, чем общие формулировки старого анонса.
- Исследовательская заметка о probes раскрывает устройство механизма, но отдельно предупреждает: экспериментальные графики из статьи не обязательно отражают классификаторы, работающие в продукте.
- Moderation API: контракт инструмента для разработчиков. Его поля нельзя выдавать за внутреннюю телеметрию ChatGPT.
- Если документ не раскрывает путь запроса или точный порог, проект оставляет этот вопрос открытым.
