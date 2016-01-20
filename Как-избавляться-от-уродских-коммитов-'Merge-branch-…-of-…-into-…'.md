## Откуда они берутся

На гитхабе могут появиться новые коммиты в той же ветке, в которую ты успел накоммитить локально.  
Верный признак:
```
git status
# On branch indigo
# Your branch and 'github/indigo' have diverged,
# and have 5 and 4 different commits each, respectively.
```

Если сейчас тупо сделать `pull` гитхабовской ветки, получится уродский коммит.

## Как бороться

Для начала найти общего "родителя".  
_Выводим лог для двух веток, indigo (локальная) и github/indigo (гитхабская). В каком-то месте они начнут разветвляться, это родитель и есть. К примеру, это 93e213a_
```
git log --graph indigo github/indigo
```
_Переходим на родительский коммит_
```
git checkout 93e213a
```
_С этой точки создаем временную ветку под перемещение_
```
git checkout -b temp
```
_Забираем свои изменения во временную ветку_
```
git cherry-pick 93e213a..последний_локальный_коммит
```
_Жестко сбрасываем рабочую ветку до момента разбежки с гитхабом_
```
git checkout indigo
git reset --hard 93e213a
```
В этот момент можно тянуть себе гитхабовскую ветку, `git status` уже не ругается на `diverged`:
```
git status
# On branch indigo
# Your branch is behind 'github/indigo' by 4 commits, and can be fast-forwarded.
#
nothing to commit (working directory clean)

git pull github indigo
```
_Ветка indigo теперь синхронизирована с гитхабом, осталось накатить поверх свои изменения которые заныканы в ветке temp_
```
git checkout temp
git rebase indigo
git checkout indigo
git merge temp
```
_ветка temp больше не нужна_
```
git branch -d temp
```

## Радуемся!
```
git status
# On branch indigo
# Your branch is ahead of 'github/indigo' by 5 commits.
#
nothing to commit (working directory clean)
```

## Всё пропало!

Чутка ошибся и убил свои коммиты? [Рефлог](https://www.google.ru/search?q=git+reflog)!