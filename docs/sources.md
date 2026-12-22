# Источники

**Срез источников: 23 декабря 2026 года.**

| Источник | Что описывает | Предел вывода |
| --- | --- | --- |
| [GPT‑6.2 in ChatGPT System Card](https://deploymentsafety.openai.com/gpt-6-2-chatgpt) | Заявление о развёртывании мер, сходных с Astra/Sol, для Bio, Cyber, Alignment и Distillation. | Формулировка о будущем развёртывании не подтверждает завершённое внедрение всех мер во всех режимах ChatGPT. |
| [GPT‑6.2 System Card](https://deploymentsafety.openai.com/gpt-6-2-astra-sol) | Двухступенчатый misuse monitor для Bio/Cyber: тематическая проверка, затем Safety Reasoner; блокировка сгенерированных ответов высокого риска. | Эта схема не описывает полный маршрут каждого сообщения ChatGPT или все остальные safeguards. |
| [Training activation classifiers for safety and alignment](https://openai.com/safety-alignment/training-activation-classifiers) | QV-attention, EMA, rolling softmax, оценку активаций по токенам, паузу стриминга, обучение, red-teaming и перенос между чекпойнтами. | Экспериментальные графики не обязательно описывают развёрнутые classifiers; веса и production-пороги не раскрыты. |
| [Moderation guide](https://developers.openai.com/api/docs/guides/moderation) | Отдельный endpoint и inline moderation в Responses и Chat Completions; категории, типы входа, стриминг и границы проверки инструментов. | Модерация возвращает результаты, а не автоматически блокирует генерацию. Её контракт не раскрывает внутренние проверки ChatGPT. |
| [Create moderation endpoint](https://developers.openai.com/api/reference/resources/moderations/methods/create) | Параметры `/moderations`, поля результата и оценки по категориям. | Оценки уверенности не задают политику приложения или универсальный порог блокировки. |
| [Introducing gpt-oss-safeguard](https://openai.com/index/introducing-gpt-oss-safeguard) | Применение передаваемой при оценке политики моделью безопасности. | Сходство с Safety Reasoner не доказывает использование тех же публичных весов внутри ChatGPT. |
| [Transparency & content moderation](https://openai.com/transparency-and-content-moderation) | Автоматические системы, человеческую проверку, меры модерации и апелляции. | Сочетание методов не означает ручной просмотр каждого сообщения. |
| [Helping ChatGPT better recognize context in sensitive conversations](https://openai.com/index/chatgpt-recognize-context-in-sensitive-conversations) | Короткие фактические safety summaries для редких ситуаций высокого риска, с узким назначением и ограниченным сроком действия. | Эти сводки не служат общей памятью или персонализацией. |
| [OpenAI and Moonshot partner to introduce earlier interventions](https://openai.com/index/violence-interventions-in-chatgpt) | Предупреждения, завершение вызывающих опасения переписок о насилии и приостановку доступа к аккаунту. | Такие меры не означают, что технология надёжно предсказывает действия человека. |

## Как читать эти ссылки

- Для вопроса «что заявлено для этой версии» начните с её System Card и проверьте дату обновления.
- Для устройства механизма и условий испытаний откройте техническую статью. Отличайте результаты эксперимента от описания рабочего развёртывания.
- [Разбор архитектуры activation probe](probe-architecture.md) подробнее объясняет опубликованные инженерные решения и отделяет их от нераскрытых параметров развёртывания.
- Для интеграции API сверяйтесь с текущей документацией. Поля публичного ответа API не являются внутренней телеметрией ChatGPT.

Неизвестные пороги и маршруты перечислены в [границах знания](limits-and-method.md). Проект не восстанавливает их по косвенным признакам.
