# MineWorld

**Alpha 14 — Echoes of the Wild** · Windows x64 · протокол 23

[**Скачать лаунчер**](https://github.com/assasinator200-collab/MineWorld-Launcher/releases/download/v1.7/MineWorldLauncher.exe) · [Обновление Alpha 14](https://github.com/assasinator200-collab/MineWorld/releases/tag/v14) · [Справочник игры](ALPHA_14.md) · [Android](https://github.com/assasinator200-collab/MineWorld-Mobile/releases/tag/v14) · [Все версии](https://github.com/assasinator200-collab/MineWorld/releases)

![Дом из кедра и сланца с медными фонарями и кострищем в MineWorld Alpha 14](images/alpha14/cedar_outpost.png)

MineWorld — блочная песочница для одиночной и совместной игры. Выживайте в лесу, стройте в творческом режиме или соберите друзей на своём сервере.

## Как начать играть

1. Скачайте и откройте [MineWorld Launcher](https://github.com/assasinator200-collab/MineWorld-Launcher/releases/download/v1.7/MineWorldLauncher.exe) на Windows x64.
2. Создайте профиль с ником или выберите существующий. Выберите **v14** и нажмите **Играть**.
3. Для первого похода создайте обычный мир с деревьями. Попробуйте зерно `124812`. Рядом с **X −8, Z −8** растут кедры, а около **X 9, Z 85** есть заброшенный лагерь.

Если при прямом запуске `MineWorld.exe` появилось сообщение «Ошибка: ник не найден», закройте игру и запустите её из профиля в лаунчере. Перед обновлением сделайте копии важных миров. Для новых областей нужен новый обычный мир. Старые карты сохраняют прежний генератор.

## Что нового в Alpha 14

| В кедровом лесу | В светящихся пещерах |
| --- | --- |
| ![Олень у поваленного кедра](images/alpha14/stag.png) | ![Грибы, кристаллы и подземный водоём](images/alpha14/geode.png) |
| Соберите ягоды, приручите волка и приготовьте еду на кострище. Ночью следите за светлячками. | Ищите кристаллы над подземными водоёмами. В святилище уклоняйтесь от замаха каменного стража. |

В обновлении появились **32 блока, 20 предметов, 26 рецептов, семь новых видов существ** и пять видов структур. Волк запоминает хозяина и последнюю команду. Для похода можно выбрать сумку на 18 ячеек или амулет для скрытного подхода к животным.

**MineWorld Sound Studio** позволяет озвучить моба, предмет, блок или окружение. Наведите прицел и нажмите **F8**. В инвентаре наведите курсор на ячейку. Запишите голос или загрузите WAV, обрежьте фрагмент и сохраните. В сети каждый слышит собственную озвучку. Пакетом можно поделиться вручную.

[Открыть справочник с ID, рецептами и описанием механик](ALPHA_14.md) · [Посмотреть исправления](ALPHA_14.md#что-исправили)

## Системные требования Windows

| Компонент | Минимальные | Рекомендуемые |
| --- | --- | --- |
| ОС | Windows 10 64-bit | Windows 10/11 64-bit |
| Процессор | Intel Core i3-10100F / AMD Ryzen 3 3100, 4+ ядра | Intel Core i5-12400F / AMD Ryzen 5 7500F, 6+ ядер |
| Оперативная память | 8 ГБ | 16 ГБ |
| Видеокарта | Intel Iris Xe / AMD Vega 8 или NVIDIA GeForce GT 1030 / AMD Radeon RX 550, 2 ГБ | NVIDIA GeForce GTX 1650 / AMD Radeon RX 6400 или лучше, 4+ ГБ |
| DirectX | 11 | 12 |
| Сеть | Широкополосное подключение к интернету | Широкополосное подключение к интернету |
| Место на диске | 1 ГБ | 2 ГБ |
| Звуковая карта | Совместимая с DirectX 9.0c | Совместимая с DirectX 9.0c |

## Серверы и хостинг

| Ядро | Для кого | Совместимость |
| --- | --- | --- |
| [Granite 1.9](https://github.com/assasinator200-collab/Granite-Server-Core/releases/tag/v1.9) | Игра с друзьями, встроенные команды и белый список | Alpha 14, протокол 23 |
| [Ember 1.9](https://github.com/assasinator200-collab/Ember-Server-Core/releases/tag/v1.9) | Сервер со своими командами и плагинами | Alpha 14, протокол 23 |

Сервер можно запустить на Windows x64 или через [EmberHost](https://emberhost.saldecraft.ru/). Обновляйте клиент и ядро вместе. Для разработки плагинов Ember доступны [документация API v1](https://github.com/assasinator200-collab/Ember-Server-Core/releases/download/v1.9/EMBER_PLUGIN_API.md) и [пример Welcome.gd](https://github.com/assasinator200-collab/Ember-Server-Core/releases/download/v1.9/Welcome.gd).

## Обратная связь

[Сообщить об ошибке](https://github.com/assasinator200-collab/MineWorld/issues). Укажите версию, режим игры и шаги, после которых возникла ошибка. Для сетевой игры добавьте название и версию ядра.
