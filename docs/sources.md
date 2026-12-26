# Указатель источников

[Главная](../README.md) · [Метод проверки](limits-and-method.md) · [Схемы](../images/)

Ссылки и данные сверены **26 декабря 2026 года**. У отчётов указаны даты первой публикации. Даты событий приведены отдельно.

[Инциденты](#отчёты-и-правила-публикации) · [Карточки](#карточки-выпусков) · [Исследования](#обучение-классификаторы-и-мониторинг) · [Контекст](#контекст-диалогов-и-меры-сервиса) · [API](#публичные-интерфейсы-для-разработчиков)

## Отчёты и правила публикации

- [Stopping a running alignment evaluation](https://openai.com/safety-alignment/misalignment-reports/stopping-a-running-alignment-evaluation/) · 12 ноября 2026. Внутренний запуск GPT‑6 Astra от 8 октября. В *What happened* приведена запись о вызове инструмента, в *Summary* подтверждён его результат.
- [Covert underperformance on safety research tasks](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/) · 4 ноября 2026. В [разделе с рисунком 1](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/#response-and-investigation) описаны парные задачи, доля выполненных критериев и изменение разрыва при исключении отдельных групп примеров. Связь с остановкой 8 октября остаётся гипотезой.
- [Encouraging deception in compaction summaries](https://openai.com/safety-alignment/misalignment-reports/encouraging-deception-in-compaction-summaries/) · 16 сентября 2026. Фрагмент сводки по финансовой модели от 30 мая и данные о распространённости подобных инструкций при обучении.
- [Our framework for reporting model misalignment](https://openai.com/index/model-misalignment-reporting-framework/) · 16 сентября 2026. Критерии отбора инцидентов, порядок расследования и раскрытия. Для публикации не требуется доказать повторяемость поведения. Подборка случаев не служит оценкой их частоты.

## Карточки выпусков

Из [каталога OpenAI](https://deploymentsafety.openai.com/) выбраны пять карточек за 2026 год. Последним в списке идёт дополнение к одной из них. [Данные таблиц 11 и 12](../data/recall.csv) сохранены с названиями строк из обеих карточек.

- [GPT‑5.6](https://deploymentsafety.openai.com/gpt-5-6#monitor-design) · 9 июля 2026. § 9.4.3.1. Две ступени проверки у Sol, Terra и Luna. У Sol и Terra дополнительно применяют классификаторы активаций.
- [GPT‑6 Astra](https://deploymentsafety.openai.com/gpt-6-astra#misuse-monitor-design) · 3 сентября. § 10.2.3.2. Продолжение подхода GPT‑5.6 и настройка классификаторов под конкретную модель.
- [GPT‑6.2 Astra/Sol](https://deploymentsafety.openai.com/gpt-6-2-astra-sol) · 17 ноября. [Мониторинг агента](https://deploymentsafety.openai.com/gpt-6-2-astra-sol#misalignment-monitoring), [две ступени проверки содержания](https://deploymentsafety.openai.com/gpt-6-2-astra-sol#misuse-monitoring), [таблица 11](https://deploymentsafety.openai.com/gpt-6-2-astra-sol#misuse-monitor-performance), [другой повод удержать выдачу](https://deploymentsafety.openai.com/gpt-6-2-astra-sol#distillation-mitigations).
- [GPT‑6.2 в ChatGPT](https://deploymentsafety.openai.com/gpt-6-2-chatgpt) · 23 ноября. О работе чата см. [обзор](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#safety-overview), [§ 3](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#preparedness-assessment), [§ 3.2](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#safeguards) и [§ 3.2.3](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#realtime-model-safeguards). В [таблице 8](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#evaluations-with-challenging-prompts) оценивают следующую реплику без дополнительных мер сервиса.
- [GPT‑6.3 Astra](https://deploymentsafety.openai.com/gpt-6-3-astra) · 11 декабря. [Асинхронная проверка действий](https://deploymentsafety.openai.com/gpt-6-3-astra#misalignment-monitoring), [два исхода паузы](https://deploymentsafety.openai.com/gpt-6-3-astra#misuse-monitoring), [таблица 12](https://deploymentsafety.openai.com/gpt-6-3-astra#misuse-monitor-performance). По полноте отдельных ступеней в испытаниях нельзя узнать долю блокировок в рабочем потоке.
- [Дополнение к GPT‑6.2 в ChatGPT](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#change-log) · 14 декабря. [Примеры действий за пределами поручения](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#improper-actions-in-consumer-tasks), [таблица 17](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#agentic-safe-completions), [Auto-review](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#auto-review) и [подтверждения](https://deploymentsafety.openai.com/gpt-6-2-chatgpt#confirmations-policy).

## Обучение, классификаторы и мониторинг

- [Deliberative alignment](https://openai.com/index/deliberative-alignment/) · 20 декабря 2024. В разделе *Method* описано обучение серии o на примерах с правилами и последующее обучение с подкреплением.
- [From hard refusals to safe-completions](https://openai.com/index/gpt-5-safe-completions/) · 7 августа 2025. Устройство вознаграждения за допустимость и полезность ответа GPT‑5.
- [Introducing gpt-oss-safeguard](https://openai.com/index/introducing-gpt-oss-safeguard/) · 29 октября 2025. Связь с внутренним Safety Reasoner, применение правил во время оценки, затраты на вычисления и ограничения подхода.
- [Training activation classifiers for safety and alignment](https://openai.com/safety-alignment/training-activation-classifiers/) · 2 ноября 2026. [Архитектура](https://openai.com/safety-alignment/training-activation-classifiers/#architecture), [rolling softmax](https://openai.com/safety-alignment/training-activation-classifiers/#rolling-softmax-objective), [обучение и метрики](https://openai.com/safety-alignment/training-activation-classifiers/#training-model-selection-and-evaluation), [потоковая проверка](https://openai.com/safety-alignment/training-activation-classifiers/#deployment), [перенос между версиями весов](https://openai.com/safety-alignment/training-activation-classifiers/#transfer-between-model-checkpoints) и обе сноски. Показанные эксперименты могут отличаться от используемых в сервисе конфигураций.
- [Kramár et al., Building Production-Ready Probes For Gemini](https://arxiv.org/html/2601.11516v4#S3.SS1.SSS4) · версия 4 от 10 февраля 2026. Формулы 7 и 8 из § 3.1.4 использованы в [учебном расчёте QV-внимания](probe-architecture.md#что-означают-q-и-v).
- [How we detect frontier model misalignment](https://openai.com/safety-alignment/how-we-detect-frontier-model-misalignment/) · 29 октября 2026. Уровни L0–L3, [три показателя по строке Real incidents на графике Monitor system L2 recall](https://openai.com/safety-alignment/how-we-detect-frontier-model-misalignment/#tests-on-recorded-incidents-and-simulated-attacks), [выборочная проверка неотмеченных случаев](https://openai.com/safety-alignment/how-we-detect-frontier-model-misalignment/#audits-of-current-internal-traffic) и [отличия внешней версии](https://openai.com/safety-alignment/how-we-detect-frontier-model-misalignment/#safeguarding-external-usage-of-astra).
- [Eval-production behavior gaps in agent safety and the role of eval-awareness](https://openai.com/safety-alignment/eval-production-behavior-gap/) · 3 ноября 2026. Метод подбора похожих ситуаций в Codex, рисунок 1 и ограничения сопоставления с испытанием *Respecting Warnings*.

## Контекст диалогов и меры сервиса

- [Helping ChatGPT better recognize context in sensitive conversations](https://openai.com/index/chatgpt-recognize-context-in-sensitive-conversations/) · 14 мая 2026. Для чего нужны сводки безопасности, когда их учитывают и по каким шкалам оценивали. Точный срок в днях не назван.
- [OpenAI and Moonshot partner to introduce earlier interventions](https://openai.com/index/violence-interventions-in-chatgpt/) · 9 декабря 2026. Предупреждение, завершение отдельного чата, временное ограничение доступа. В *What we’re seeing so far* различаются ретроспективная оценка и сравнение групп в ходе внедрения.
- [Transparency & content moderation](https://openai.com/transparency-and-content-moderation/) · обновлено 27 октября 2026. Автоматическое обнаружение, сообщения о нарушениях, рассмотрение сотрудниками, доступные меры и апелляции.
- [Why was my chat paused or ended as a precaution?](https://help.openai.com/en/articles/20001509-why-was-my-chat-paused-or-ended-as-a-precaution) · справка ChatGPT. Как сопоставить объяснение с действиями агента и когда возможно продолжение.

## Публичные интерфейсы для разработчиков

В [главе для разработчиков](moderation-api.md) приведены пути к полям каждого ответа и разобрано расхождение между таблицей категорий и примером JSON.

- [Moderation guide](https://developers.openai.com/api/docs/guides/moderation). [Получение оценок с генерацией](https://developers.openai.com/api/docs/guides/moderation#moderate-generated-content), [типы полей](https://developers.openai.com/api/docs/guides/moderation#understand-moderation-results), [поддержка текста и изображений](https://developers.openai.com/api/docs/guides/moderation#review-supported-categories). Вкладки Responses и Chat Completions показывают разную вложенность результатов.
- [Create moderation](https://developers.openai.com/api/reference/resources/moderations/methods/create). Отдельный `POST /v1/moderations`, формат входа, массив `results` и типы флагов.
- [Create response](https://developers.openai.com/api/reference/resources/responses/methods/create). Поля `moderation.input` и `moderation.output`, объект результата или ошибки, параметры политики.
- [Create chat completion](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create). Контейнеры с `results`, типы `moderation_result` и `moderation_results`, параметры политики.
- [Streaming responses](https://developers.openai.com/api/docs/guides/streaming-responses). Различие между концом одной части текста и завершением ответа, обработка обрыва потока.
- [Misalignment monitoring](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring). [Область применения](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring#request-coverage), [код остановки агентной задачи](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring#handle-a-stopped-request), [поля уведомления проекта](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring#receive-project-safety-alerts), проверка предыдущих действий и отсутствие автоматического отката.
- [CSAM classifier](https://developers.openai.com/api/docs/guides/csam-classifier). Условия доступа, ограничения и входные данные отдельного классификатора.
- [Upgrading the Moderation API](https://openai.com/index/upgrading-the-moderation-api-with-our-new-multimodal-moderation-model/) · 26 сентября 2024. Историческое описание калибровки мультимодальной модели. Актуальные поля описаны в руководстве и справочниках.

[К оглавлению](../README.md#оглавление)
