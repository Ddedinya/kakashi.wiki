Чтобы установить kakashi, вы можете скачать готовый бинарник [отсюда](https://github.com/Ddedinya/kakashi/releases), или скомпилировать kakashi самостоятельно, используя инструкцию в [readme](https://github.com/Ddedinya/kakashi/blob/master/README.md).

### Запуск на Windows
После компиляции или загрузки и распаковки архива с готовым бинарником переименуйте папку config_sample в config и просто запустите akashi.exe.

### Запуск на Linux
Для начала нужно установить Qt5 и Qt5 WebSockets для работы kakashi.

Как пример:
Ubuntu 20.04/Debian 10: `apt-get install qt5-default libqt5websockets5`
Ubuntu 22.04/Debian 11 и выше: `apt-get install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libqt5websockets5`

Далее, после компиляции или загрузки и распаковки архива с готовым бинарникаом переименуйте папку config_sample и запустите файл akashi через терминал ИЗ ПОД ПАПКИ С ЭТИМ ЖЕ ФАЙЛОМ.

ПРИМЕЧАНИЕ! Для запуска kakashi в фоне можно использовать следующую команду: `nohup ./akashi &`
