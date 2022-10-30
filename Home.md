Welcome to the smart-dep wiki!

## Датасеты по детектированию людей и лиц

<html>
<body>
<!--StartFragment-->

Название | Ссылка | Кол-во аннотированных изображений | Вес датасета | Замечание
-- | -- | -- | -- | --
WIDER FACE | http://shuoyang1213.me/WIDERFACE/ | 32,203 изображения и 393,703 аннотированных лиц на них. | 1,4GB |  
Flickr-Faces-HQ Dataset | https://github.com/NVlabs/ffhq-dataset  https://drive.google.com/open?id=1ZX7QOy6LZuTLTnsOtQk-kmKq2-69l5hu | 70000 аннотированных картинок, по одному выделенному лицу для каждого изображения | 955GB | для каждой картинки выделено одно лицо, на многих кадрах более одного
YouTube Faces DB | https://www.cs.tau.ac.il/~wolf/ytfaces/ | около 620.000 аннотированных картинок, по одному выделенному лицу для каждого изображения | 12GB | для каждой картинки выделено одно лицо, но есть видео с несколькими лицами в кадре
FDDB | http://vis-www.cs.umass.edu/fddb/ | 2850 изображений и 5171 аннотированых лиц на них |   | размечена часть датасета

<!--EndFragment-->
</body>
</html>

## [Архитектурная схема](https://raw.githubusercontent.com/lsd-maddrive/smart-dep/develop/Architecture.drawio)

## [Плейлист по проекту](https://www.youtube.com/playlist?list=PLdRYu473gKJTOqr9c-7RrXbeUnmBV-Abe)

## Стек технологий

### TimescaleDB (PostgreSQL)

База данных с очень сильными возможностями по обработке больших данных с плагином обработки времянных рядов.

### RabbitMQ

Брокер сообщений, который поддерживает протокол MQTT (посредством плагина).

### Python (Flask)

Фреймворк для разработки сервера с HTTP API.

### Vue.js

Фреймворк для реализации веб-интерфейса.

### Micropython

Используется как прошивка для микроконтроллеров.

[https://micropython.org/](https://micropython.org/)

## Ссылки

- [“How to Approach OTA Updates for IoT” by Temboo](https://link.medium.com/dvOERRmuc7)