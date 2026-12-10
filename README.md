<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/logo-dark.png">
    <img src="img/logo-light.png" width="128" alt="MazzaBIM">
  </picture>
</p>

<h1 align="center">MazzaBIM</h1>

<p align="center">
  Надстройка для Autodesk Revit 2024, 2025, 2026 и 2027.<br>
  Визуализация модели, инженерный калькулятор, модель в телефоне, таблицы в спецификации.
</p>

<p align="center">
  <a href="https://github.com/lekkrit/MazzaBIM/releases/latest/download/MazzaBIM-Setup.exe"><img src="https://img.shields.io/badge/Скачать-MazzaBIM--Setup.exe-0E7490?style=for-the-badge" alt="Скачать MazzaBIM-Setup.exe"></a>
  <a href="https://github.com/lekkrit/MazzaBIM/releases/latest"><img src="https://img.shields.io/github/v/release/lekkrit/MazzaBIM?style=for-the-badge&label=версия&color=0B1F33" alt="Последняя версия"></a>
</p>

После установки в Revit появляется вкладка **MazzaBIM**. Обновления приходят сами: значок MazzaBIM в трее
находит новую версию, проверяет её подпись и ставит, когда Revit закрыт. Любую функцию можно выключить в менеджере
обновлений, если она не нужна.

## Как установить

1. Скачать [MazzaBIM-Setup.exe](https://github.com/lekkrit/MazzaBIM/releases/latest/download/MazzaBIM-Setup.exe).
2. Запустить и отметить свои версии Revit. Права администратора не нужны.
3. Открыть Revit.

Удалить — «Параметры → Приложения → MazzaBIM».

## Что внутри

**Визуализация**

<table>
<tr><td width="56" align="center"><img src="img/icons/visualization.png" width="40" height="40"></td><td width="190"><b>Визуализация</b></td><td>Модель в отдельном окне: небо, тени, облёт и ходьба, рентген сквозь стены с цветом систем, потоком и скоростью воздуха, карта, запись видео. Правки в Revit видны сразу</td></tr>
<tr><td width="56" align="center"><img src="img/icons/visualizationplus.png" width="40" height="40"></td><td width="190"><b>Визуализация+</b></td><td>То же окно на Unreal Engine: отражённый свет, трассировка лучей, качество до эпического</td></tr>
</table>

**Воздуховоды**

<table>
<tr><td width="56" align="center"><img src="img/icons/ductroute.png" width="40" height="40"></td><td width="190"><b>Трасса воздуховодов</b></td><td>Панель у меню правой кнопки: трасса стрелками, звенья по 1,25 м, нарезка, участок, отметка, соединения, заглушки</td></tr>
<tr><td width="56" align="center"><img src="img/icons/ductarea.png" width="40" height="40"></td><td width="190"><b>Площадь воздуховодов</b></td><td>Длина и площадь металла воздуховодов и фитингов с запасом — в параметры элементов и в Excel для заказа на заводе</td></tr>
<tr><td width="56" align="center"><img src="img/icons/airvelocity.png" width="40" height="40"></td><td width="190"><b>Проверка скоростей</b></td><td>Список воздуховодов, фитингов и арматуры, где скорость воздуха выше предела: щелчок выделяет элемент, подсветка на виде красным и жёлтым</td></tr>
</table>

**Трубы**

<table>
<tr><td width="56" align="center"><img src="img/icons/piperoute.png" width="40" height="40"></td><td width="190"><b>Трасса труб</b></td><td>Панель у меню правой кнопки: трасса стрелками, уклон, пара фреона и рефнеты по правилу 1 м, участок, отметка, соединения, заглушки</td></tr>
</table>

**Расчёты**

<table>
<tr><td width="56" align="center"><img src="img/icons/calculator.png" width="40" height="40"></td><td width="190"><b>Инженерный калькулятор</b></td><td>Перевод единиц, скорость и размер воздуховода, расход теплоносителя, потери в трубе. В полях можно писать выражения</td></tr>
</table>

**Виды и листы**

<table>
<tr><td width="56" align="center"><img src="img/icons/sectionbox.png" width="40" height="40"></td><td width="190"><b>3D-подрезка</b></td><td>3D-вид с подрезкой по выбранным элементам, в том числе из связи. Запас в мм или %, рамка вдоль трубы или стены</td></tr>
<tr><td width="56" align="center"><img src="img/icons/mobileexport.png" width="40" height="40"></td><td width="190"><b>Модель в телефон</b></td><td>Планы, разрезы и 3D в одном HTML-файле с интерфейсом как в BIM-редакторе: открывается в браузере телефона без программ и интернета</td></tr>
<tr><td width="56" align="center"><img src="img/icons/mobilemarkupsimport.png" width="40" height="40"></td><td width="190"><b>Пометки из телефона</b></td><td>Пометки, нарисованные пальцем на телефоне, возвращаются в проект линиями детализации на те же виды</td></tr>
</table>

**Excel**

<table>
<tr><td width="56" align="center"><img src="img/icons/tabletoschedule.png" width="40" height="40"></td><td width="190"><b>Таблица в спецификацию</b></td><td>Таблица из Excel, Word или буфера — в спецификацию Revit на листе, с объединениями, границами и шрифтами</td></tr>
</table>

## Обновления

Менеджер обновлений запускается вместе с Windows и проверяет новые версии каждые 4 часа. Скачанный установщик
сверяется с подписанным описанием выпуска — подменённый файл не установится. Если новая версия не понравилась,
в менеджере есть «Вернуть версию».

## Требования

Windows 10 или 11, Autodesk Revit 2024, 2025, 2026 или 2027. Ничего дополнительно ставить не нужно.
