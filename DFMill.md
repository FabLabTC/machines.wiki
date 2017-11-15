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


## [gcodetools](https://github.com/cnc-club/gcodetools)

Отличный плагин для Inkscape. Мануал [здесь](http://www.cnc-club.ru/gcodetoolsru), есть [обучающие видео на русском](http://www.cnc-club.ru/forum/viewtopic.php?f=15&t=34&start=400&p=27427#p27427).

Установка на Linux:

```
cd /usr/share/inkscape/extensions
sudo wget https://github.com/cnc-club/gcodetools/archive/master.zip
unzip master.zip
rm master.zip
```


## Симуляция

Прежде чем загружать G-код в станок, его можно проверить. 

Наилучший софт для этого - [Camotics](http://camotics.org/) (бывший `openscam`)

Если на Ubuntu после запуска Camotics говорит: 

```
openscam: error while loading shared libraries: libv8.so.3.14.5: cannot open shared object file: No such file or directory
```

Нужно установить `libv8-dev` : `sudo apt-get install libv8-dev`