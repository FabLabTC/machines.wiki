Wanhao Duplicator 4S

Прошивка по умолчанию: Sailfish 7.7 (https://www.thingiverse.com/thing:32084)

Рабочий объём: 225 х 150 х 145

Settngs -> Printer -> Custom FDM printer

Формат G-кода который нативно читает принтер: x3g (расширенная версия s3g, акроним от Sanguino3 Gcode). Спецификация языка [тут](https://github.com/makerbot/s3g/blob/master/doc/s3gProtocol.md). Более машиночитаемая спецификация - в [constants.py](https://github.com/makerbot/s3g/blob/d7991b8ba85502222c99852a6bb29c68d2dd63ef/makerbot_driver/constants.py)

Типичные скорости - 115200 (Gen4, MightyBoard) или 38400 baud (Gen3)

G-code Flavor: Makerbot

Утилита для конвертации gcode в x3g: [gpx](https://github.com/markwal/GPX)

Самый простой способ установить Slic3r в Ubuntu/LinuxMint : `sudo apt-get install slic3r`

Команды, которые могут быть полезны для того чтобы убедиться что принтер настроен правильно 

```
dmesg | grep tty
echo "G0 X0 Y0" | gpx -s -i /dev/ttyACM0
echo "M135 T0" | gpx -s -i /dev/ttyACM0
M106 P1
```

`dmesg | grep tty` - чтоб определить нужный порт