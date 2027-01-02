# Lumi - политика конфиденциальности

Обновлено 3 января 2027 г., для версии 6.7 и новее. В версии 6.6 все то же, только Lumi не переключает Bluetooth и нет отметок через 10 минут, час и 6 часов, в версии 6.5 нет и кнопки «Предложить идею», в версиях 4.90-6.4 нет и отметок о первых шагах. Приложение: Lumi, раньше называлось «Островок» (`com.paperisland.app`).
Связь с разработчиком: burstshadow19@gmail.com.

## Коротко
Уведомления, экран и все, что Lumi видит ради капсулы, обрабатываются только на телефоне и никуда не уходят. Рекламы нет. Разработчику уходят только отчеты о сбоях и, первые дни после установки, безымянные отметки, до какого шага настройки дошло дело (и то и другое автоматически, выключается одним переключателем), а еще отчет диагностики и идеи, если пользователь сам нажмет «Отправить разработчику» или «Предложить идею». Сам Lumi нигде не добавляет в них тексты уведомлений, имена, номера и аккаунты.

## Что Lumi видит и зачем
- Уведомления (доступ к уведомлениям, включает пользователь в настройках Android): заголовок и текст уведомлений, название приложения, сведения о звонке, трек и обложка из плеера. Нужны, чтобы показать в капсуле музыку, звонок, сообщение, таймер или поездку. На телефон не записываются и не передаются. Недавние сообщения чата (текст, имя, фото из уведомления) и ответы, отправленные из капсулы, Lumi до суток держит в оперативной памяти, чтобы показать переписку в карточке: после перезапуска Lumi или телефона их нет. Если в сообщении есть код подтверждения, Lumi кладет его в буфер обмена только по нажатию «Копировать» в капсуле.
- Спецвозможности (AccessibilityService, включает пользователь в настройках Android): только то, какие окна сейчас на экране и какое приложение открыто. Скриншот, блокировку экрана и системные кнопки «Назад», «Домой», «Недавние» служба нажимает только по действию пользователя в капсуле (быстрые кнопки или жест, который он сам настроил). Нужны, чтобы рисовать капсулу поверх строки состояния, прятать ее при открытой шторке и видео на весь экран, не повторять музыку или звонок, когда они и так открыты, и открывать шторку свайпом. Если пользователь отвечает на звонок из капсулы, а приложение звонка не берет трубку, служба нажимает системную кнопку «Ответить» в баннере звонка или в шторке. Текст в приложениях Lumi не читает и ничего не нажимает внутри приложений.
- Календарь (только если пользователь разрешит): название и время ближайшей встречи, чтобы напомнить о ней за 15 минут.
- Bluetooth (только если пользователь разрешит): уровень заряда подключенных наушников, а если пользователь поставил кнопку или жест «Bluetooth» - включить и выключить его по нажатию.
- Звонки (только если пользователь разрешит): ответить на звонок или сбросить его по нажатию в капсуле, когда Android скрыл кнопки звонилки.
- Состояние сети и батареи: значки связи, заряд и мощность зарядки в капсуле.
- Изменение системных настроек (только если пользователь включит для жеста «Автоповорот»): переключает автоповорот экрана и больше ничего.
- Микрофон, камера и запись экрана (кольцо у камеры, выключается в настройках «Микрофон и камера»): только сам факт, что какое-то приложение их включило, - без имени приложения и без доступа к звуку или картинке. Lumi сам не пользуется ни микрофоном, ни камерой.

## Что хранится
На телефоне: настройки приложения, список приложений, из которых приходили уведомления и музыка (их имена пакетов, для фильтров в настройках), и короткий служебный журнал событий без текста уведомлений. Журнал удаляется вместе с приложением или при очистке его данных. Настройки и эти списки (без журнала) с версии 4.91 попадают в резервную копию Android, если она включена на телефоне: она хранится в аккаунте Google пользователя, разработчик ее не видит, и нужна, чтобы настройки вернулись после переустановки или на новом телефоне.

## Что уходит разработчику
- Отчет о сбое - автоматически, если приложение упало или зависло: модель и производитель телефона, версия Android, версия Lumi, место сбоя в коде, служебный журнал перед сбоем и случайный идентификатор установки (не связан с аккаунтом или номером телефона). Выключается переключателем «Сообщать о сбоях» в разделе Помощь.
- Отчет диагностики - только когда пользователь сам нажмет «Отправить разработчику» в разделе Помощь: то же, плюс размеры экрана и выреза камеры, состояние капсулы, служебный журнал (какое приложение прислало уведомление или играет музыку - имя пакета, и что сделала капсула) и причина и комментарий, если пользователь их укажет.
- Идея - только когда пользователь сам отправит ее через «Предложить идею»: что он написал, модель и производитель телефона, версия Android, версия Lumi, язык и тот же случайный идентификатор установки, чтобы одного человека не посчитать дважды. Служебного журнала в ней нет.
- Отметки о первых шагах - автоматически, только у новых установок и только первые 10 дней, каждая один раз: Lumi открыли, посмотрели на капсулу, перешли в настройки, включили спецвозможности, включили доступ к уведомлениям, закончили или отложили настройку, капсула работает через 10 минут, час, 6 часов, день и неделю после установки (в 6.5 и 6.6 - только через день и неделю). В отметке: сам шаг, время, версия Lumi, производитель телефона, версия Android, язык и откуда поставлен Lumi (Google Play или нет). Идентификатора установки в ней нет, и связать отметки между собой или с телефоном нельзя: они нужны, чтобы посчитать, на каком шаге люди бросают настройку. Выключаются тем же переключателем «Сообщать о сбоях».
Lumi не добавляет в это тексты и заголовки уведомлений, имена, номера телефонов, содержимое экрана, местоположение и аккаунты. В комментарий к отчету и в идею попадает только то, что пользователь написал сам.

Отчеты, идеи и отметки хранятся в Google Firebase (Crashlytics и Cloud Firestore, Google LLC). Отчеты нужны только для поиска и исправления ошибок, идеи - чтобы решить, что добавить в Lumi, отметки - только чтобы сделать первую настройку проще. Передача шифруется (HTTPS). Все это хранится до 90 дней, затем удаляется. Удалить отчеты и идеи раньше можно, написав на почту разработчика.

## Как удалить данные
Все, что хранится на телефоне, удаляется вместе с приложением или кнопкой «Очистить данные» в настройках Android. Отчеты и идеи, которые уже ушли разработчику, удаляются сами через 90 дней. Чтобы удалить их раньше, достаточно написать на burstshadow19@gmail.com с темой «Удалить мои данные Lumi» и указать модель телефона и примерно, когда Lumi был установлен: разработчик удалит отчеты и идеи с этого телефона и ответит письмом. Отметки о первых шагах по письму не найти, потому что в них не сказано, чьи они: они тоже удаляются сами через 90 дней. Чтобы новые отчеты о сбоях и отметки не уходили, есть переключатель «Сообщать о сбоях» в разделе Помощь.

## Передача третьим лицам
Нет. Данные не продаются и не передаются третьим лицам, кроме Google как поставщика хранения (Firebase).

## Дети
Приложение не предназначено для детей и не собирает данных о них.

## Изменения
Если политика изменится, новая версия появится по этой же ссылке с новой датой.

---

# Lumi - Privacy Policy

Updated January 3, 2027, for version 6.7 and later. Version 6.6 works the same way, but does not switch Bluetooth and sends no marks after 10 minutes, an hour and 6 hours; version 6.5 has no "Suggest an idea" button either; versions 4.90 to 6.4 send no setup marks either. App: Lumi, formerly Ostrovok (Островок) (`com.paperisland.app`).
Contact: burstshadow19@gmail.com.

## In short
Notifications, the screen and everything else Lumi sees to show the capsule are processed on the device only and never leave it. There are no ads. The developer receives only crash reports and, in the first days after installing, anonymous marks of how far the setup got (both automatic, one switch turns them off), and a diagnostic report or an idea when the user taps "Send to developer" or "Suggest an idea". Lumi itself never puts notification text, names, phone numbers or accounts in them.

## What the app sees and why
- Notifications (notification access, enabled by the user in Android settings): notification title and text, app name, call details, the current track and its cover. Used only to show music, calls, messages, timers or rides in the capsule. Not written to storage and not shared. Recent chat messages (text, name and photo from the notification) and replies sent from the capsule are held in memory for up to a day to show the chat on the card; once Lumi or the phone restarts, they are gone. If a message contains a verification code, Lumi puts it on the clipboard only when the user taps "Copy" in the capsule.
- Accessibility (AccessibilityService, enabled by the user in Android settings): only which windows are on screen and which app is in front. It takes a screenshot, locks the screen or presses the system Back, Home and Recents buttons only when the user does that in the capsule (quick buttons or a gesture they set up). Used to draw the capsule above the status bar, hide it while the notification shade or full-screen video is open, avoid repeating music or a call when that app is already open, and open the shade on a swipe. If the user answers a call from the capsule and the calling app does not pick up, the service presses the system's own Answer button in the call banner or the notification shade. The app does not read the text of other apps and does not perform actions inside them.
- Calendar (only if the user allows it): title and time of the next meeting, for a reminder 15 minutes before.
- Bluetooth (only if the user allows it): battery level of connected headphones and, if the user has set up a Bluetooth button or gesture, turning Bluetooth on and off when they tap it.
- Phone calls (only if the user allows it): answer or end a call when the user taps the capsule and Android has hidden the dialer's own buttons.
- Network and battery state: connection icons, battery level and charging power in the capsule.
- Modify system settings (only if the user turns it on for the "Auto-rotate" gesture): switches screen auto-rotate and nothing else.
- Microphone, camera and screen recording (a ring round the camera, can be turned off in the "Microphone and camera" setting): only the fact that some app turned them on, without the app's name and without any access to the sound or picture. Lumi itself never uses the microphone or the camera.

## What is stored
On the device: the app's settings, the list of apps that posted notifications or played music (their package names, for the filters in settings), and a short diagnostic event log without notification text. The log is deleted when the app is uninstalled or its data is cleared. Since version 4.91 the settings and these lists (not the log) are included in Android's own backup if it is turned on on the phone: it is kept in the user's Google account, the developer cannot see it, and it brings the settings back after a reinstall or on a new phone.

## What is sent to the developer
- Crash report - automatically when the app crashes or freezes: phone make and model, Android version, app version, where in the code it failed, the diagnostic log before the crash and a random installation ID (not linked to any account or phone number). Can be turned off with the "Report crashes" switch in Help.
- Diagnostic report - only when the user taps "Send to developer" in Help: the same, plus the screen and camera cutout sizes, the capsule's state, the diagnostic log (which app posted a notification or plays music - its package name - and what the capsule did) and the reason and comment, if the user gives them.
- Idea - only when the user sends one with "Suggest an idea": what they wrote, phone make and model, Android version, Lumi version, language and the same random installation ID, so that one person is not counted twice. It has no diagnostic log.
- Setup marks - automatic, only from new installs and only in the first 10 days, each one sent once: Lumi was opened, the capsule was tried, the settings were opened, accessibility was turned on, notification access was turned on, the setup was finished or put off, the capsule still works 10 minutes, an hour, 6 hours, a day and a week after installing (in 6.5 and 6.6 only a day and a week). A mark holds the step, the time, the Lumi version, the phone's make, the Android version, the language and whether Lumi came from Google Play. It has no installation ID, and marks cannot be linked to each other or to a phone: they are there to count at which step people give up on the setup. The same "Report crashes" switch turns them off.
Lumi does not add notification text or titles, names, phone numbers, screen content, location or accounts to any of this. The comment to a report and the idea hold only what the user wrote.

Reports, ideas and marks are stored in Google Firebase (Crashlytics and Cloud Firestore, Google LLC). Reports are used only to find and fix bugs, ideas to decide what to add to Lumi, marks only to make the first setup easier. All of it is sent encrypted (HTTPS), kept for up to 90 days and then deleted. To have reports or ideas deleted sooner, email the developer.

## Deleting your data
Everything stored on the phone is deleted when Lumi is uninstalled or its data is cleared in Android settings. Reports and ideas already sent to the developer are deleted on their own after 90 days. To have them deleted sooner, email burstshadow19@gmail.com with the subject "Delete my Lumi data", your phone model and roughly when you installed Lumi: the developer deletes the reports and ideas from that phone and replies by email. Setup marks cannot be found that way, since nothing in them says whose they are: they are deleted on their own after 90 days too. To stop new crash reports and marks, turn off "Report crashes" in Help.

## Sharing with third parties
None. Data is not sold or shared with third parties, except Google as the storage provider (Firebase).

## Children
The app is not directed at children and collects no data about them.

## Changes
If this policy changes, the new version will be published at the same address with a new date.
