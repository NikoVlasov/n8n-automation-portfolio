# Studio intake workflows in n8n

[Русская версия](#ru)

## From a Telegram voice message to a project brief

In this demo, a client sends an 11-second voice message asking for three vertical clips with subtitles from a 40-minute interview. They ask whether Friday is possible and promise to send the footage that evening.

The bot replies in the same chat with a brief. It records Friday as a requested deadline and flags a question that affects the quote: will the client supply timestamps, or should the editor review the interview and select the clips?

![Telegram voice message and the bot’s reply in Russian](telegram-brief.png)

n8n retrieves the recording from Telegram. A JavaScript step updates the file extension for upload, Groq transcribes the audio, and a language model turns the transcript into a brief. Telegram posts it as a reply to the original message.

![n8n workflow for transcription, briefing and Telegram delivery](voice-brief-workflow.png)

## Subtitle order intake

A form collects the subtitle language, video duration and due date. n8n saves each order in a table and assigns its status by duration.

| Video duration | Status | What the manager sees |
|---|---|---|
| Up to and including 30 minutes | Accepted | A new row in the orders table |
| Over 30 minutes | Pending review | A Telegram alert with the order number, language, duration and due date |

In a test run, order **#12** requested English subtitles for a **40-minute** video due **2 December 2026**. It triggered a review alert. An order of exactly **30 minutes** was accepted automatically.

<a id="ru"></a>

## Автоматизация приёма заявок в n8n

### Голосовое сообщение → бриф для видеостудии

В демо клиент за 11 секунд описывает заказ: из 40-минутного интервью нужно сделать три вертикальных ролика с субтитрами. Бот отвечает на голосовое в Telegram. В брифе он отмечает пятницу как желаемый срок и предлагает уточнить, кто подберёт фрагменты. От этого зависит, закладывать ли в смету просмотр всего интервью. Выше показаны ответ бота и схема успешного запуска.

### Приём заказов на субтитры

Клиент указывает язык, длительность видео и срок сдачи. Заказ появляется в таблице. До 30 минут включительно n8n ставит статус «принят». Если видео длиннее, заявка получает статус «на проверке», а менеджеру приходит уведомление в Telegram. Например, тестовый заказ №12 на английские субтитры к 40-минутному видео попал на проверку.
