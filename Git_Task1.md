# Информация и подготовка

Git — это [система контроля версий](https://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9E-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%B5-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B9).

## Установка и настройка

1. Качаем и устанавливаем git: https://git-for-windows.github.io/
2. Производим [первоначальную настройку](https://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9F%D0%B5%D1%80%D0%B2%D0%BE%D0%BD%D0%B0%D1%87%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-Git)
3. Выбираем Notepad++ в качестве редактора для git
  1. Для 32-битных систем: ```git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"```

  2. Для 64-битных систем: ```git config --global core.editor "'C:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"```

## Использование

Читаем [Введение](https://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git)

Можно/нужно пропустить информацию о других системах, но обязательно прочитайте и запомните абзац про три состояния.

### Создание (и клонирование) репозитория
Читаем страницу [2.1 Основы Git - Создание Git-репозитория](https://git-scm.com/book/ru/v1/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-Git-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D1%8F)

### Запись изменений
Читаем страницу [2.2 Основы Git - Запись изменений в репозиторий](https://git-scm.com/book/ru/v1/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%97%D0%B0%D0%BF%D0%B8%D1%81%D1%8C-%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B9-%D0%B2-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B9)

Примечание: в руководстве предполагается, что вы пользуетесь текстовым редактором vim, поэтому когда вы встретите строчку '''vim README''' считайте, что здесь предполагается редактирование файла README каким-то текстовым редактором.

### Просмотр истории коммитов
Поверхностно читаем страницу [2.3 Основы Git - Просмотр истории коммитов](https://git-scm.com/book/ru/v1/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%9F%D1%80%D0%BE%D1%81%D0%BC%D0%BE%D1%82%D1%80-%D0%B8%D1%81%D1%82%D0%BE%D1%80%D0%B8%D0%B8-%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D0%BE%D0%B2)

Достаточно запомнить команды ```git log``` и ```git log -p```

### Отмена изменений
Читаем страницу [2.4 Основы Git - Отмена изменений](https://git-scm.com/book/ru/v1/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%9E%D1%82%D0%BC%D0%B5%D0%BD%D0%B0-%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B9)

### Работа с удалёнными репозиториями
Читаем страницу [2.5 Основы Git - Работа с удалёнными репозиториями](https://git-scm.com/book/ru/v1/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%83%D0%B4%D0%B0%D0%BB%D1%91%D0%BD%D0%BD%D1%8B%D0%BC%D0%B8-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D1%8F%D0%BC%D0%B8)

Главное — запомнить ```git fetch```, ```git pull``` и ```git push```.

# Задания
1. Зарегистрироваться на github.com и создать задачу в https://github.com/UrFU-Programming/Info/issues на добавление вас в организацию UrFU-Programming. Тем, кто уже добавлен или кому я уже отправил приглашения — задачу создавать не нужно.
2. "Форкнуть" репозиторий https://github.com/UrFU-Programming/XsOs (Справа вверху кнопка Fork. Непонятно, как форкать — гуглите.)
3. Создать в своём форке крестиков-ноликов как минимум по десять задач.