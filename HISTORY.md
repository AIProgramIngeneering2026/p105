# История команды

Событие засчитывается, только если в issue есть ссылка на хеш/PR/review и короткое объяснение.
Парная интеграция засчитывается обоим, если оба указали один хеш/PR и свою роль.

- [x] атомарные коммиты (по одному от каждого участника):
    - @GlebMoskalev: `dca1139` (серия 1)
    - @lench228: `5079cbd` (серия 2)
    - @dislikke: `f68c688` (серия 3)
    - @AlexPlay0: `1ce3886` (серия 4)
    - @EgorBoyckov: `7d76a46` (серия 5)
    - @RonLevioso-tech: `adf463e` (серия 6)
    - @Nmbwj: `722808d` (серия 7)
- [x] естественный конфликт разрешён: `e3544f1` (канон: сохранены записи серий 6 и 7)
- [ ] найдена внутренняя несогласованность: S? сломался после <hash>
- [ ] git bisect: good=`da495d7`, bad=<hash>, culprit=<hash>
- [ ] решение: fix / revert / подтяжки — <ссылка>
- [ ] rebase: <old> → <new>
- [x] PR + review: https://github.com/GlebMoskalev/p105/pull/3
- [ ] cherry-pick / backport: <link>
- [ ] тег v0.4 и release notes
- [ ] TBD-шаг: короткая ветка, сразу в main — <hash>
- [ ] GitFlow-шаг: release-ветка + backport — <link>

## Рефлексия
Нехватка времени

## Схема истории

```mermaid
gitGraph
  commit id: "7d12e1a каркас"
  branch canon/v1
  commit id: "da495d7 канон v1"
  checkout main
  merge canon/v1 id: "PR#1"
  branch scene/GlebMoskalev
  commit id: "dca1139 серия 1"
  checkout main
  merge scene/GlebMoskalev id: "PR#2"
  branch scenes/lench288
  commit id: "0ba68d7 серия 2"
  checkout main
  merge scenes/lench288 id: "PR#4"
  branch scene/dislikke
  commit id: "f68c688 серия 3"
  checkout main
  merge scene/dislikke id: "PR#5"
  branch scene/ronlevioso-tech
  commit id: "adf463e серия 6"
  checkout main
  merge scene/ronlevioso-tech id: "PR#6"
  branch scene-AlexPlay0
  commit id: "1ce3886 серия 4"
  checkout main
  merge scene-AlexPlay0 id: "PR#7"
  branch scene/nmbwj
  commit id: "722808d серия 7"
  commit id: "e3544f1 конфликт"
  checkout main
  merge scene/nmbwj id: "PR#8"
  branch scene/egor-lekarstva
  commit id: "7d76a46 серия 5"
  commit id: "f68bd7f merge main"
  checkout main
  merge scene/egor-lekarstva id: "914b56a PR#3"
```