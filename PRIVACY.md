# Lumi - политика конфиденциальности

Действует с 28 ноября 2026 г. (версия 4.90 и новее). Приложение: Lumi, раньше называлось «Островок» (`com.paperisland.app`).
Связь с разработчиком: burstshadow19@gmail.com.

## Коротко
Уведомления, экран и все, что Lumi видит ради капсулы, обрабатываются только на телефоне и никуда не уходят. Рекламы нет, за тем, как ты пользуешься приложением, никто не следит. Разработчику уходят только отчеты о сбоях (автоматически, можно выключить) и отчет диагностики, если пользователь сам нажмет «Отправить разработчику». В них нет текстов уведомлений, имен, номеров и аккаунтов.

## Что Lumi видит и зачем
- Уведомления (доступ к уведомлениям, включает пользователь в настройках Android): заголовок и текст уведомлений, название приложения, сведения о звонке, трек и обложка из плеера. Нужны, чтобы показать в капсуле музыку, звонок, сообщение, таймер или поездку. На телефон не записываются и не передаются. Недавние сообщения чата (текст, имя, фото из уведомления) и ответы, отправленные из капсулы, Lumi до суток держит в оперативной памяти, чтобы показать переписку в карточке: после перезапуска Lumi или телефона их нет. Если в сообщении есть код подтверждения, Lumi кладет его в буфер обмена только по нажатию «Копировать» в капсуле.
- Спецвозможности (AccessibilityService, включает пользователь в настройках Android): только то, какие окна сейчас на экране и какое приложение открыто. Скриншот, блокировку экрана и системные кнопки «Назад», «Домой», «Недавние» служба нажимает только по действию пользователя в капсуле (быстрые кнопки или жест, который он сам настроил). Нужны, чтобы рисовать капсулу поверх строки состояния, прятать ее при открытой шторке и видео на весь экран, не повторять музыку или звонок, когда они и так открыты, и открывать шторку свайпом. Если пользователь отвечает на звонок из капсулы, а приложение звонка не берет трубку, служба нажимает системную кнопку «Ответить» в баннере звонка или в шторке. Текст в приложениях Lumi не читает и ничего не нажимает внутри приложений.
- Календарь (только если пользователь разрешит): название и время ближайшей встречи, чтобы напомнить о ней за 15 минут.
- Bluetooth (только если пользователь разрешит): уровень заряда подключенных наушников.
- Звонки (только если пользователь разрешит): ответить на звонок или сбросить его по нажатию в капсуле, когда Android скрыл кнопки звонилки.
- Состояние сети и батареи: значки связи, заряд и мощность зарядки в капсуле.
- Изменение системных настроек (только если пользователь включит для жеста «Автоповорот»): переключает автоповорот экрана и больше ничего.
- Микрофон, камера и запись экрана (кольцо у камеры, выключается в настройках «Микрофон и камера»): только сам факт, что какое-то приложение их включило, - без имени приложения и без доступа к звуку или картинке. Lumi сам не пользуется ни микрофоном, ни камерой.

## Что хранится
На телефоне: настройки приложения, список приложений, из которых приходили уведомления и музыка (их имена пакетов, для фильтров в настройках), и короткий служебный журнал событий без текста уведомлений. Журнал удаляется вместе с приложением или при очистке его данных. Настройки и эти списки (без журнала) с версии 4.91 попадают в резервную копию Android, если она включена на телефоне: она хранится в аккаунте Google пользователя, разработчик ее не видит, и нужна, чтобы настройки вернулись после переустановки или на новом телефоне.

## Что уходит разработчику
- Отчет о сбое - автоматически, если приложение упало или зависло: модель и производитель телефона, версия Android, версия Lumi, место сбоя в коде, служебный журнал перед сбоем и случайный идентификатор установки (не связан с аккаунтом или номером телефона). Выключается переключателем «Сообщать о сбоях» в разделе Помощь.
- Отчет диагностики - только когда пользователь сам нажмет «Отправить разработчику» в разделе Помощь: то же, плюс размеры экрана и выреза камеры, состояние капсулы, служебный журнал (какое приложение прислало уведомление или играет музыку - имя пакета, и что сделала капсула) и причина и комментарий, если пользователь их укажет.
В отчетах нет текстов и заголовков уведомлений, имен, номеров телефонов, содержимого экрана, местоположения и аккаунтов.

Отчеты хранятся в Google Firebase (Crashlytics и Cloud Firestore, Google LLC) и используются только для поиска и исправления ошибок. Передача шифруется (HTTPS). Отчеты хранятся до 90 дней, затем удаляются. Удалить отчеты раньше можно, написав на почту разработчика.

## Как удалить данные
Все, что хранится на телефоне, удаляется вместе с приложением или кнопкой «Очистить данные» в настройках Android. Отчеты, которые уже ушли разработчику, удаляются сами через 90 дней. Чтобы удалить их раньше, достаточно написать на burstshadow19@gmail.com с темой «Удалить мои данные Lumi» и указать модель телефона и примерно, когда Lumi был установлен: разработчик удалит отчеты с этого телефона и ответит письмом. Чтобы новые отчеты о сбоях не уходили, есть переключатель «Сообщать о сбоях» в разделе Помощь.

## Передача третьим лицам
Нет. Данные не продаются и не передаются третьим лицам, кроме Google как поставщика хранения (Firebase).

## Дети
Приложение не предназначено для детей и не собирает данных о них.

## Изменения
Если политика изменится, новая версия появится по этой же ссылке с новой датой.

---

# Lumi - Privacy Policy

Effective November 28, 2026 (version 4.90 and later). App: Lumi, formerly Ostrovok (Островок) (`com.paperisland.app`).
Contact: burstshadow19@gmail.com.

## In short
Notifications, the screen and everything else Lumi sees to show the capsule are processed on the device only and never leave it. There are no ads and no usage tracking. The developer receives only crash reports (automatic, can be turned off) and a diagnostic report when the user taps "Send to developer". They contain no notification text, names, phone numbers or accounts.

## What the app sees and why
- Notifications (notification access, enabled by the user in Android settings): notification title and text, app name, call details, the current track and its cover. Used only to show music, calls, messages, timers or rides in the capsule. Not written to storage and not shared. Recent chat messages (text, name and photo from the notification) and replies sent from the capsule are held in memory for up to a day to show the chat on the card; once Lumi or the phone restarts, they are gone. If a message contains a verification code, Lumi puts it on the clipboard only when the user taps "Copy" in the capsule.
- Accessibility (AccessibilityService, enabled by the user in Android settings): only which windows are on screen and which app is in front. It takes a screenshot, locks the screen or presses the system Back, Home and Recents buttons only when the user does that in the capsule (quick buttons or a gesture they set up). Used to draw the capsule above the status bar, hide it while the notification shade or full-screen video is open, avoid repeating music or a call when that app is already open, and open the shade on a swipe. If the user answers a call from the capsule and the calling app does not pick up, the service presses the system's own Answer button in the call banner or the notification shade. The app does not read the text of other apps and does not perform actions inside them.
- Calendar (only if the user allows it): title and time of the next meeting, for a reminder 15 minutes before.
- Bluetooth (only if the user allows it): battery level of connected headphones.
- Phone calls (only if the user allows it): answer or end a call when the user taps the capsule and Android has hidden the dialer's own buttons.
- Network and battery state: connection icons, battery level and charging power in the capsule.
- Modify system settings (only if the user turns it on for the "Auto-rotate" gesture): switches screen auto-rotate and nothing else.
- Microphone, camera and screen recording (a ring round the camera, can be turned off in the "Microphone and camera" setting): only the fact that some app turned them on, without the app's name and without any access to the sound or picture. Lumi itself never uses the microphone or the camera.

## What is stored
On the device: the app's settings, the list of apps that posted notifications or played music (their package names, for the filters in settings), and a short diagnostic event log without notification text. The log is deleted when the app is uninstalled or its data is cleared. Since version 4.91 the settings and these lists (not the log) are included in Android's own backup if it is turned on on the phone: it is kept in the user's Google account, the developer cannot see it, and it brings the settings back after a reinstall or on a new phone.

## What is sent to the developer
- Crash report - automatically when the app crashes or freezes: phone make and model, Android version, app version, where in the code it failed, the diagnostic log before the crash and a random installation ID (not linked to any account or phone number). Can be turned off with the "Report crashes" switch in Help.
- Diagnostic report - only when the user taps "Send to developer" in Help: the same, plus the screen and camera cutout sizes, the capsule's state, the diagnostic log (which app posted a notification or plays music - its package name - and what the capsule did) and the reason and comment, if the user gives them.
Reports contain no notification text or titles, names, phone numbers, screen content, location or accounts.

Reports are stored in Google Firebase (Crashlytics and Cloud Firestore, Google LLC) and used only to find and fix bugs. They are sent encrypted (HTTPS), kept for up to 90 days and then deleted. To have them deleted sooner, email the developer.

## Deleting your data
Everything stored on the phone is deleted when Lumi is uninstalled or its data is cleared in Android settings. Reports already sent to the developer are deleted on their own after 90 days. To have them deleted sooner, email burstshadow19@gmail.com with the subject "Delete my Lumi data", your phone model and roughly when you installed Lumi: the developer deletes the reports from that phone and replies by email. To stop new crash reports, turn off "Report crashes" in Help.

## Sharing with third parties
None. Data is not sold or shared with third parties, except Google as the storage provider (Firebase).

## Children
The app is not directed at children and collects no data about them.

## Changes
If this policy changes, the new version will be published at the same address with a new date.
