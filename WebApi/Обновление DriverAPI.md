# Обновление DriverAPI

На VisualStudio выбираем DriverAPI, нажимаем правой кнопкой мыши и выбираем Publish

![Пункт Publish](images/DriverAPI_Publish.png)

Если в целях публикации отсутствует папка, то создаем новую через `+ New`

![+ New](images/PublishTarget_New.png)

В открывшемся окне выбираем Folder

![Цель публикации Folder](images/PublishTarget_Folder.png)

И нажимаем `Finish`

После, нажав на `Show all`

Настраиваем публикацию выбирая в Deployment Mode - Self-Contained

![Deployment Mode - Self-Contained](images/Publish_Self-Contained.png)

Нажимаем `Publish`

После завершения публикации нажимаем на текст справа от нажписи Target Location

![Publish Target Location](images/PublishTarget_Location.png)

Копируем все файлы и переносим во временную папку на сервере

Копируем актуальные файлы конфигурации `NLog.config` и `appsettings.Production.json` с заменой

В диспетчере IIS выбираем обновляемый сайт, нажимаем на него правой кнопкой мыши и выбираем пункт `Остановить`

![Остановить запустить сайт](images/StartStopSite.png)

Очищаем C:\inetpub\DriversAPI от содержимого
Копируем содержимое временной папки в C:\inetpub\DriversAPI

В диспетчере IIS выбираем обновляемый сайт, нажимаем на него правой кнопкой мыши и выбираем пункт `Запустить`