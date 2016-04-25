Git — это [система контроля версий](https://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9E-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%B5-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B9).

## Установка и настройка

1. Качаем и устанавливаем git: https://git-for-windows.github.io/
2. Производим [первоначальную настройку](https://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9F%D0%B5%D1%80%D0%B2%D0%BE%D0%BD%D0%B0%D1%87%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-Git)
3. Выбираем Notepad++ в качестве редактора для git
  1. Для 32-битных систем: ```git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"```

  2. Для 64-битных систем: ```git config --global core.editor "'C:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"```
4. Добавляем сокращения:
```
git config --global alias.co checkout
git config --global alias.st status
```

## Использование

[Введение](https://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git)

[Основы](https://git-scm.com/book/ru/v1/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git)

[Инструменты](https://git-scm.com/book/ru/v1/%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B-Git)

### Работа с несколькими репозиториями

```git remote add <название репозитория> <адрес репозитория>```
```git remote add urfu https://github.com/UrFU-Programming/IsitMessenger.git```

Теперь для того, чтобы принять изменения из urfu, можете сделать:
```
git pull --rebase urfu master
```

Для записи изменений:
```
git push urfu master:master
```

То есть, для дополнительных репозиториев нужно указывать ветки. Главная ветка (обычно, по-умолчанию) называется master.

При записи изменений вы можете указать, что хотите записать изменения из определённой локальной ветки в определённую удалённую. Для этого используется конструкция ```<локальная ветка>:<удалённая ветка>```. В качестве ветки можно указывать определённые коммиты по их hash-id.