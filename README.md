# Demo-form: подсказки по компаниям и ИП

Веб-компонент `<hint-widget>` на чистом JavaScript: пользователь вводит название, ИНН, ОГРН или адрес, выбирает организацию из подсказок [DaData](https://dadata.ru), и поля формы заполняются автоматически. Сделан 17 марта 2023 года (по датам коммитов), автор: Олег ([Oleg4311](https://github.com/Oleg4311)), full-stack разработчик.

**Демо (GitHub Pages):** https://oleg4311.github.io/dadata-company-form/

![Список подсказок](docs/screenshot.png)

*Снимок локально запущенной страницы. Организации и реквизиты вымышленные: ответ API подменён при проверке.*

## Что внутри

- Custom Element с Shadow DOM и `<template>`.
- Запрос к API подсказок DaData (`suggest/party`), до 5 вариантов.
- Заполняются тип (организация или ИП), краткое и полное наименование, ИНН / КПП и адрес.

## Запуск

Сборка и зависимости не нужны:

```bash
python -m http.server 8000
```

и откройте http://localhost:8000.

### Свой ключ DaData

В `form.js`, в переменной `token`, записан клиентский API-ключ: по документации DaData он предназначен для кода страницы. Для своего запуска или форка получите собственный ключ в личном кабинете DaData и подставьте его вместо имеющегося: лимиты запросов привязаны к ключу. Секретный ключ DaData в код страницы добавлять нельзя.

## Ограничения

- Работа с настоящим API при проверке в ноябре 2026 года не проверялась (запросы перехватывались), поэтому действует ли ключ из репозитория, неизвестно.
- Ошибки запроса выводятся только в консоль браузера.
- Запрос отправляется на каждое изменение поля, без задержки (debounce).
- Подсказки выбираются только мышью, управления с клавиатуры нет.
- Автоматических тестов в репозитории нет.

## Что поправлено позже

В 2026 году с помощью Claude Code:

- записи без адреса больше не ломают список и заполнение формы;
- у ИП не остаётся лишний разделитель после ИНН;
- запоздавший ответ на старый запрос не показывается;
- данные из API выводятся как текст, а не как HTML;
- удалён пустой `style.css`, добавлено это описание.

Исходное состояние отмечено тегом `original`.

## English

A vanilla JavaScript web component (March 2023) that autocompletes Russian company and sole-proprietor details using the DaData suggestions API. No build step; serve the folder statically. `form.js` contains a client-side API key (intended by DaData for page code); use your own key for your own deployment. Verified with intercepted, synthetic API responses only. Fixes and this README were added in 2026 with Claude Code; the original state is tagged `original`.
