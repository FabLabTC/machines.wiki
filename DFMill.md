# Возможности

![](https://i.imgur.com/6bFXKxU.jpg)

| Параметр      | Значение      |
| ------------- |:-------------:|
| Рабочая область обработки (ДхШхВ), мм  | 400x450x120   |
| Мощность шпинделя, кВт | 2.2    |
| Дискретность позиционирования, мм | 0.0016 |
| Точность позиционирования, мм/100 мм | 0.05 |
| Тип цанги | ER |

## Пострпроцессоры

Производитель рекомендует использовать ArtCAM. У него конечно есть [бесплатная версия под Windows](http://www.artcam.com/free/), но софт проприетарный поэтому его рассматривать не будем.

## SVG

[gcodetools](https://github.com/cnc-club/gcodetools) - плагин для Inkscape. Мануал [здесь](http://www.cnc-club.ru/gcodetoolsru)


## Симуляция

Прежде чем загружать G-код в станок, его можно проверить. 

Наилучший софт для этого - [Camotics](http://camotics.org/) (бывший `openscam`)

Если на Ubuntu после запуска Camotics говорит: 

```
openscam: error while loading shared libraries: libv8.so.3.14.5: cannot open shared object file: No such file or directory
```

Нужно установить `libv8-dev` : `sudo apt-get install libv8-dev`