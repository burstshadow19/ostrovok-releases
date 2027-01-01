# Lumi - удаление данных

Приложение Lumi (раньше «Островок», com.paperisland.app), разработчик PaperIsland.

В Lumi нет аккаунтов. На серверы попадают только отчёты о сбоях, диагностические отчёты, начиная с версии 6.5 безымянные отметки о шагах первой настройки, а с 6.6 - идеи, которые вы сами отправили через «Предложить идею» (см. [политику конфиденциальности](PRIVACY.md)). Удалить отчёты и идеи можно так:

1. Напишите на burstshadow19@gmail.com с темой «Lumi: удаление данных».
2. Укажите модель телефона и примерную дату сбоя, отправки отчёта или идеи. Если писали комментарий или идею, добавьте текст - так проще их найти.
3. Разработчик удалит найденные отчёты и идеи в течение 30 дней и ответит на письмо.

Что удаляется: отчёты о сбоях, диагностические отчёты и идеи в Firebase (Crashlytics и Cloud Firestore) вместе со случайным идентификатором установки. После удаления ничего не хранится. Без запроса всё это удаляется само через 90 дней.

Отметки о шагах настройки по письму не найти: в них не сказано, с какого они телефона. Они тоже удаляются сами через 90 дней.

Данные на телефоне (настройки, списки приложений, журнал) удаляются, если очистить данные Lumi в настройках Android или удалить приложение. Копию настроек в резервной копии Android можно удалить в настройках резервного копирования вашего аккаунта Google.

---

# Lumi - data deletion

App: Lumi (formerly "Ostrovok", com.paperisland.app), developer PaperIsland.

Lumi has no accounts. The only data sent to servers is crash reports, diagnostic reports, since version 6.5 anonymous marks of which first-run setup steps are done, and since 6.6 ideas you sent yourself with "Suggest an idea" (see the [privacy policy](PRIVACY.md)). To have reports and ideas deleted:

1. Email burstshadow19@gmail.com with the subject "Lumi: data deletion".
2. Include your phone model and the approximate date of the crash, report or idea. If you wrote a comment or an idea, include the text, so it is easier to find.
3. The developer deletes the matching reports and ideas within 30 days and replies to your email.

What is deleted: crash reports, diagnostic reports and ideas in Firebase (Crashlytics and Cloud Firestore), together with the random installation ID. Nothing is kept after deletion. Without a request, all of it is deleted automatically after 90 days.

Setup marks cannot be found by email, since nothing in them says which phone they came from. They are deleted automatically after 90 days too.

Data on the phone (settings, app lists, log) is removed when you clear Lumi's data in Android settings or uninstall the app. The copy of settings in your Android backup can be deleted in your Google account's backup settings.
