

Builder(options)
===============

###options.declName

Type: `string`

Имя собираемой декларации.

###options.deployPath

Type: `string`

Default: `/deploy`

Путь до папки с собранными файлами в браузере.

###options.levels

Type: `array.<string>`
Default: `['/blocks']`

Пути папок БЭМ уровней.

###options.techs

Type: `array.<string>`

Список используемых технологий.

###options.techModules

Type: `array.<object>`

Модули со сборщиками технологий.

Например:
```
techsModules: [
    require('broccoli-bem-build-techs'),
    require('broccoli-bem-test-techs')
]
```

Tech
====

###Tree(levelsTree, deps, options)

Плагин для broccoli для сборки технологии.

**levelsTree** &mdash; Входное дерево с файлами технологии.

**deps** &mdash; Объект с зависимостями.

**options** &mdash; Опции сборщика.

###suffixes

Type: `array`

Список суффиксов файлов технологии.<br>
Например: `['js', 'css']`

###preprocessor

Type: `boolean`

Является ли технология препроцессором.<br>
Результаты работы препроцессоров не включаются в финальный резльтат.

###postprocessor

Type: `boolean`

Является ли технология постпроцессором.<br>
Результаты работы постпроцессоров заменяют результаты обрабатываемой технологии.

###prevTechs
Type: `array`

Список технологий, которые должны быть собраны раньше текущей.<br>
В levelsTree для текущей технологии будут объединены её собственные файлы и файлы, полученные в результате выполнения предыдущих технологий. 

###nextTechs
Type: `array`

Список технологий, которые должны быть собраны после текущей.