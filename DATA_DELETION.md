# Lumi - удаление данных

Приложение Lumi (раньше «Островок», com.paperisland.app), разработчик PaperIsland.

В Lumi нет аккаунтов. На серверы попадают только отчёты о сбоях, диагностические отчёты и, начиная с версии 6.5, безымянные отметки о шагах первой настройки (см. [политику конфиденциальности](PRIVACY.md)). Удалить отчёты можно так:

1. Напишите на burstshadow19@gmail.com с темой «Lumi: удаление данных».
2. Укажите модель телефона и примерную дату сбоя или отправки отчёта. Если писали комментарий к отчёту, добавьте его - так проще найти ваши отчёты.
3. Разработчик удалит найденные отчёты в течение 30 дней и ответит на письмо.

Что удаляется: отчёты о сбоях и диагностические отчёты в Firebase (Crashlytics и Cloud Firestore) вместе со случайным идентификатором установки. После удаления ничего не хранится. Без запроса отчёты удаляются сами через 90 дней.

Отметки о шагах настройки по письму не найти: в них не сказано, с какого они телефона. Они тоже удаляются сами через 90 дней.

Данные на телефоне (настройки, списки приложений, журнал) удаляются, если очистить данные Lumi в настройках Android или удалить приложение. Копию настроек в резервной копии Android можно удалить в настройках резервного копирования вашего аккаунта Google.

---

# Lumi - data deletion

App: Lumi (formerly "Ostrovok", com.paperisland.app), developer PaperIsland.

Lumi has no accounts. The only data sent to servers is crash reports, diagnostic reports and, since version 6.5, anonymous marks of which first-run setup steps are done (see the [privacy policy](PRIVACY.md)). To have the reports deleted:

1. Email burstshadow19@gmail.com with the subject "Lumi: data deletion".
2. Include your phone model and the approximate date of the crash or report. If you wrote a comment with a report, include it too, so your reports are easier to find.
3. The developer deletes the matching reports within 30 days and replies to your email.

What is deleted: crash and diagnostic reports in Firebase (Crashlytics and Cloud Firestore), together with the random installation ID. Nothing is kept after deletion. Without a request, reports are deleted automatically after 90 days.

Setup marks cannot be found by email, since nothing in them says which phone they came from. They are deleted automatically after 90 days too.

Data on the phone (settings, app lists, log) is removed when you clear Lumi's data in Android settings or uninstall the app. The copy of settings in your Android backup can be deleted in your Google account's backup settings.
