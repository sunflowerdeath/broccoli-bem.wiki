## Что это такое

Это плагин для сборки БЭМ-проектов для системы сборки фронтенда Broccoli.

_Broccoli &ndash; это крутая штука, можно подробнее прочитать в этом [блог-посте](http://www.solitr.com/blog/2014/02/broccoli-first-release/)_
_или в [документации](https://github.com/broccolijs/broccoli)._

## Зачем я это сделал

Для того чтобы сделать использование БЭМа легче и комфортнее.
Чтобы в собрщике было как можно меньше настроек и правил использования.

## Возможности

* Работа с файлами зависимостей.

    Формат файлов с зависимостями немного отличается от `deps.js`.
    Файлы имеют расширение `deps.json` и выглядят как-то так:

    ```
    {
      "blocks": [
        {
          "name": "anotherBlock",
          "items": [
            "anotherBlock__elem",
            "anotherBlock_mod"
          ]
        }
      ],
      "items": [
        "block__elem",
        "block_mod_val"
      ]
    }
    ```
    
    Нет никаких `techs, mustDeps, shouldDeps, noDeps`, чтобы было проще и понятней.

    Порядок сборки зависимостей всегда такой:

    - другие блоки и их элементы и модификаторы
    - сам блок (его не нужно указывать)
    - его элементы и модификаторы
    
* Поддержка основных технологий сборки: `js, css, images`.
    <br>
  Пре- и пост-процессоры: `scss, autoprefixer, es6`.
* Соурс-мапы в `debug` режиме и минификация кода в `production` режиме.
* Возможность добавлять дополнительные технологии как отдельные модули.
* Очень быстрая пересборка засчёт кэширования.
* Сервер для разработки и LiveReload засчет встроенной в Broccoli функциональности.

## Как это использовать

Сначала надо установить broccoli и broccoli-bem:

```
npm install broccoli
npm install --global broccoli-cli
npm install broccoli-bem
```

Затем, создать файл `Brocfile.js` в папке проекта и настроить сборку:

```
var bem = require('broccoli-bem')

module.exports = bem({
  blockName: 'index', // Cобираемый блок
  levels: ['path/to/level'] // Пути уровней переопределения
})
```

Чтобы выполнить сборку, используется команда `broccoli build deploy-dir`.
<br>
Чтобы запустить сервер для разработки &ndash; `broccoli serve`.

## Ссылки на документацию

* [Структура проекта](https://github.com/sunflowerdeath/broccoli-bem/blob/master/docs/projects.md)
* [Настройки](https://github.com/sunflowerdeath/broccoli-bem/blob/master/docs/api.md)
* [Список технологий](https://github.com/sunflowerdeath/broccoli-bem/blob/master/docs/techs.md)