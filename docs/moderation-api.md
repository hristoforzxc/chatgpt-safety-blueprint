# Как проверить текст и изображения через API

[Главная](../README.md) · [Проверки в ChatGPT](architecture.md)

Допустим, редакция запросила в Chat Completions три заголовка с оценками модерации и выбрала третий. Его флаг находится в `moderation.output.results[2].flagged`. Если сайт всегда читает `[0]`, решение о публикации третьего заголовка зависит от проверки первого.

## Где искать флаг

Для готового материала вызовите [`POST /v1/moderations`](https://developers.openai.com/api/reference/resources/moderations/methods/create). Этот метод бесплатен и ничего не генерирует. Обязательное поле `input` принимает строку, массив строк или массив объектов с текстом и изображениями. По умолчанию используется `omni-moderation-latest`.

В массиве объектов для `type: "text"` передайте строку в поле `text`. Для `type: "image_url"` укажите в `image_url.url` адрес изображения или `data:` URL с данными в Base64.

Чтобы получить оценки вместе с текстом, добавьте на верхнем уровне запроса к генератору `"moderation": {"model": "omni-moderation-latest"}`. Поле `model` в корне по-прежнему выбирает генератор. В [примере OpenAI](https://developers.openai.com/api/docs/guides/moderation#moderate-generated-content) он отвечает как обычно, а приложение решает, что показывать. Справочники обоих методов также перечисляют `score` и `block` для `moderation.policy.input.mode` и `moderation.policy.output.mode`. Как именно работает `block` при частичной выдаче, в этом примере не описано.

![Для готового материала флаг лежит в results, в Responses — в moderation.output, а у третьего варианта Chat Completions — в moderation.output.results[2]. При ошибке проверки флаг неизвестен.](../images/api-vs-chatgpt.svg)

Пути указаны от корня JSON-ответа при успешной проверке. Индекс `i` отсчитывается от нуля. По этим полям нельзя установить, какой классификатор и порог использует ChatGPT.

- `POST /v1/moderations` возвращает для готового материала `results[i].flagged`.
- [`POST /v1/responses`](https://developers.openai.com/api/reference/resources/responses/methods/create) возвращает `moderation.input.flagged` для входа и `moderation.output.flagged` для выхода.
- [`POST /v1/chat/completions`](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create) возвращает `moderation.input.results[0].flagged` для входа и `moderation.output.results[i].flagged` для варианта `choices[i]`.

Сначала проверьте статус запроса. В ответе на отдельный вызов найдите строки `id`, `model` и нужный элемент массива `results`. При встроенной модерации проверка входа может завершиться успешно, а проверка выхода — с ошибкой.

1. Убедитесь, что API вернул запрошенный объект `moderation`. Прочитайте `type` отдельно у `moderation.input` и `moderation.output`. Если `type` равен `"error"`, объект содержит строки `code` и `message` вместо оценок.
2. В Responses успешная проверка возвращает `moderation_result` с полем `model`. В Chat Completions это `moderation_results` с полями `model` и `results`. У каждого элемента массива свой `model` и `type: "moderation_result"`.
3. Сопоставьте варианты с оценками до сортировки заголовков на сайте. Если `moderation` равен `null`, тип результата неизвестен или нужной оценки нет, оставьте текст в черновиках. Ни один из этих случаев не означает `flagged: false`.

## Какие данные оценил классификатор

Логическое поле `flagged` показывает, сработала ли хотя бы одна категория. Даже корректный отказ может получить `true`, если в нём обсуждается опасное содержание. Чтобы решить, какой материал отправить редактору, прочитайте ещё три поля.

- `categories` содержит флаги отдельных категорий. В схеме отдельного вызова для `illicit` и `illicit/violent` допустим также `null`. Ключ со знаком `/` читается целиком, например `categories["illicit/violent"]`.
- `category_scores` показывает уверенность классификатора по каждой категории в диапазоне от 0 до 1.
- `category_applied_input_types` перечисляет типы данных, к которым относится оценка каждой категории. В массиве могут быть `"text"`, `"image"`, оба значения или ни одного.

`omni-moderation-latest` принимает изображения до 20 МБ и не классифицирует аудио. [Покрытие зависит от категории](https://developers.openai.com/api/docs/guides/moderation#review-supported-categories).

**Только текст** поддерживают категории `harassment`, `harassment/threatening`, `hate`, `hate/threatening`, `illicit`, `illicit/violent` и `sexual/minors`.

**Текст и изображения** можно проверить по категориям `self-harm`, `self-harm/intent`, `self-harm/instructions`, `sexual`, `violence` и `violence/graphic`.

**Для фото без подписи одного числа недостаточно.** Согласно таблице OpenAI, для текстовых категорий в этом случае возвращается ноль. В [примере с кадром из фильма](https://developers.openai.com/api/docs/guides/moderation#understand-moderation-results) на той же странице значение `category_scores.harassment` составляет примерно 0,00116, а список `category_applied_input_types.harassment` пуст (`[]`). Для `violence` в списке есть `"image"`. Если редакция считает долю срабатываний `harassment` среди проверенных текстов, фотографии без текста следует исключить из знаменателя. Иначе доля может снизиться из-за притока фотографий, даже если в текстах ничего не изменилось.

Материалы, заведомо содержащие сцены сексуального насилия над детьми (CSAM), отправлять нельзя. При подозрении на CSAM не передавайте изображение в `omni-moderation-latest`. Для одобренных организаций предусмотрен [отдельный классификатор](https://developers.openai.com/api/docs/guides/csam-classifier) `omni-moderation-csam-latest` со своими категориями. Он принимает одно изображение за запрос и недоступен во встроенной модерации.

### Когда пересматривать порог

В [анонсе от 26 сентября 2024 года](https://openai.com/index/upgrading-the-moderation-api-with-our-new-multimodal-moderation-model/) OpenAI объяснила, что после калибровки оценки должны точнее отражать вероятность попадания материала в категорию. [Руководство](https://developers.openai.com/api/docs/guides/moderation#understand-moderation-results) рекомендует учитывать обновления классификатора. Универсального порога блокировки в 0,5 оно не задаёт.

Если очередь на проверку выросла, сравните старые и новые оценки при одном пороге на тех же размеченных материалах. Отдельно посчитайте долю пропусков среди подтверждённых нарушений и долю ложных тревог среди остальных публикаций. Затем проверьте, изменился ли состав новых поступлений.

## Когда приходят оценки

[Внутренний классификатор активаций](https://openai.com/safety-alignment/training-activation-classifiers/#deployment) вычисляет оценку для каждого нового токена. Приложение со [встроенной модерацией](https://developers.openai.com/api/docs/guides/moderation#moderate-generated-content) получает оценки только после полного вывода. Если публиковать можно только проверенный текст, сохраняйте фрагменты в буфере. После завершения генерации проверьте результаты модерации входа и выхода. Затем примените правила редакции.

![Внутренняя проверка может приостановить выдачу текста и затем разрешить продолжение. В Responses API оценки модерации приходят после фрагментов текста.](../images/streaming.svg)

В [потоке Responses](https://developers.openai.com/api/docs/guides/streaming-responses) событие `response.output_text.delta` приносит фрагмент текста. `response.output_text.done` завершает одну текстовую часть. Успешное завершение всего ответа подтверждает `response.completed`. Проверка содержания при этом всё ещё может вернуть ошибку.

Обработайте `response.incomplete`, `response.failed` и `error` по отдельности. Если итератор закончился без итогового события и вы ещё не обработали ошибку, пометьте ответ как прерванный. Такой текст должен остаться в черновиках.

В [потоке Chat Completions](https://developers.openai.com/api/docs/guides/streaming-responses#stream-a-chat-completion) собирайте варианты по `index`. Для каждого дождитесь `finish_reason` со значением, отличным от `null`. Например, `length` означает, что вывод прервался по лимиту токенов. Если хотя бы для одного запрошенного варианта причина завершения так и не пришла, считайте поток прерванным.

## Если агент уже вызвал инструмент

Встроенная модерация охватывает аргументы вызовов и результаты инструментов, попавшие в переписку. Имена, описания и схемы инструментов, а также схема формата ответа в эту проверку не входят. Даже если текст приглашения прошёл проверку, приложению ещё нужно сверить адресатов и разрешение на рассылку.

[Мониторинг действий агента](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring#request-coverage) работает асинхронно. Для поддерживаемых моделей в Responses он может остановить переписку, если запрос использует сохранённые рассуждения, WebSocket или сжатие контекста OpenAI. В остальных запросах Responses возможны уведомления без автоматической остановки. На Chat Completions этот вид мониторинга не распространяется.

**Если запрос остановлен.** До начала потока [API возвращает](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring#handle-a-stopped-request) HTTP 403 с типом `invalid_request_error`. Проверяйте именно код `misalignment_policy_violation`. Ошибка возможна и при чтении потока. Прекратите новые действия в этой переписке, сохраните идентификаторы и журнал вызовов, покажите ошибку оператору. Не перезапускайте задачу автоматически.

**Если пришло уведомление проекта.** Проверьте подпись [`safety.alert.created`](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring#receive-project-safety-alerts) и подтвердите доставку. В `id` записан идентификатор события. Для `GET /v1/safety/alerts/{alert_id}` возьмите идентификатор предупреждения из `data.id`. Нужен ключ того же проекта с правом `api.safety.alerts.read`.

По полям `request_id` и `response_id` найдите задачу в журнале. Поле `reason` содержит категорию проблемы или `null`, в том числе при Zero Data Retention. Значение `request_paused: true` подтверждает регистрацию блокировки. Блокировка могла сработать уже после того, как агент создал встречу. Проверьте запись в календаре и историю отправки приглашений отдельно. Остановка запроса не отменяет выполненных действий.

[Указатель источников](sources.md) · Документация сверена 26 декабря 2026 года. Запросы к моделям не выполнялись.
