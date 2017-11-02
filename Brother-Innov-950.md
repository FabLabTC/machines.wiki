# Возможности

Размер рабочего поля (пяльцы) - 10x10 см (но можно и больше при больших пяльцах)
Максимум - 10 x 17 см

# Ключевые характеристики 


# Пошаговая инструкция по вышивке логотипа из векторного файла

## Швейная машина Brother Innov 950 принимает на вышивку два вида формата: pes и dst. 
[Подробнее о форматах для вышивки](https://www.embroidery.com/help.ec?docid=225)

В данном гайде мы будем конвертировать в dst.
--------------------------------------------------------------------------------

1. Inkscape
   1. Установите Inkscape
      ```bash
      sudo apt install inkscape
      ```
2. Расширение-конвертер Inkscape **SVG -> CSV** [inkscape-embroidery]
   1. Установка зависимостей (для Debian, all-in-one):
      ```bash
      sudo apt install python-shapely python-appdirs python-networkx python-backports.functools-lru-cache
      ```

    [Источник](https://github.com/lexelby/inkscape-embroidery#python-dependencies)

   2. Установка расширения
      ```bash
      # клонирование репозитория в текущую папку
      git clone https://github.com/lexelby/inkscape-embroidery
      # перемещение содержимого в пользовотельскую папку Inkscape расширений
      mv inkscape-embroidery/* $HOME/.config/inkscape/extensions
      # удаление пустой папки
      rm -rf inkscape-embroidery
      ```
   3. Перезапустите Inkscape. Убедитесь, что расширение установлено: проверьте наличие пункта меню **Расширения -> Embroidery**
   4. Использование:
      1. Изобразите прямоугольник с заливкой и обводкой (Ctrl+Shift+F)
      2. Конвертируйте его в контур **Контур -> Оконтурить объект**
      3. Перейдите в меню **Расширения -> Embroidery -> Embroider**
      4. Укажите директорию для сохранения 
      5. Примените **Aply** с дефолтными настройками

      Расширение создаст файл *.csv (где * - имя вашего исходного SVG файла) в указанной вами директории.
      Для получения более качественного результата воспользуйтесь [гайдом][guide] по настройке параметров расширения.
4. Конвертер **CSV -> DST** [Embroidermodder]
   1. Клонируйте репозиторий Embroidermodder
      ```bash
      git clone https://github.com/Embroidermodder/Embroidermodder.git
      ```
   2. Соберите только конвертер libembroidery-convert
      ```bash
      cd Embroidermodder/libembroidery-convert/
      qmake && make
      # подробнее о возможны форматах конвертации
      ./libembroidery-convert --help
      ```
   3. Конвертируйте в DST-формат
      ```bash
      libembroidery-convert$ ./libembroidery-convert $HOME/Downloads/TEST/drawing.csv $HOME/Downloads/TEST/drawing.dst
      ```

[inkscape-embroidery]: https://github.com/lexelby/inkscape-embroidery
[Embroidermodder]: https://github.com/Embroidermodder/Embroidermodder
[guide]: https://github.com/lexelby/inkscape-embroidery#embroidery-parameters

# Где покупать расходники

## Ткань

## Нитки

## Иголки

## Стабилизирующий материал (флизелин)
