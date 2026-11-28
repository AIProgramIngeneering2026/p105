# История команды

Событие отмечено выполненным, если для него есть реальный коммит или review и пояснение в issue.

## Чек-лист событий

- [x] Атомарные коммиты участников: @Artem1KN `68c4c8c`, @Waltans `c0071df`, @Vanilonnn `849efcb`, @d3cider `e8f254f`, @LukeMasters2001 `e27a0d0`, @Kirioko `66dfc7d`, @samibirhanu `6c09e8b`.
- [x] Естественные конфликты разрешены с сохранением обеих сторон; разрешение ветки сцены 2 — `304325f`, merge PR #2 — `173e0bc`.
- [x] Найдена несогласованность S6: после `e84cbd9` канон называл командира Сигурдом, а сцены продолжали называть его Торном; в итоговом каноне оставлено имя Торн (`ca13b9f`).
- [x] `git bisect`: good=`32d09f4`, bad=`f9a97e4`, culprit=`e84cbd9` (проверка S6: имя командира в каноне соответствует сценам).
- [x] Решение — fix: согласовать имя командира и сохранить правила главных ворот и северной калитки; PR #2 и merge PR #7 (`ca13b9f`).
- [ ] Rebase: в истории и issue не найдено пары старого и нового хеша.
- [x] PR + review: PR #4 получил review от @LukeMasters2001 — [review](https://github.com/Waltans/p105/pull/4#pullrequestreview-6096751484).
- [ ] Cherry-pick / backport: переноса коммита в `release/v0.3` не было.
- [ ] Тег `v0.4` и release notes: заметки подготовлены в этом PR; тег ставится после его merge.
- [ ] TBD: короткая ветка с прямым merge в `main` не зафиксирована.
- [ ] GitFlow: release-ветка есть, backport через cherry-pick не зафиксирован.

## Рефлексия

Самым трудным было свести параллельные изменения в `canon.md` и `index.md`, не потеряв намерения авторов. Проверка S6 обнаружила расхождение имени командира после серии 1; команда согласовала канон с последующими сценами. Для ворот сохранили оба правила: главные открываются по приказу, а северная калитка позволяет выйти, не открывая их. Backport в сезон 1 и короткий TBD merge в истории не зафиксированы.

## Схема основных веток и merge-коммитов

```mermaid
gitGraph
  commit id:"7d12e1a"
  branch phase_a
  commit id:"e008ceb"
  commit id:"075defb"
  checkout main
  merge phase_a id:"32d09f4"

  branch scene_03
  commit id:"33ee570"
  checkout main
  branch scene_01
  commit id:"e84cbd9"
  checkout main
  branch scene_02
  commit id:"c0071df"
  checkout main
  merge scene_03 id:"d234c5d"
  merge scene_01 id:"f9a97e4"
  checkout scene_02
  merge main id:"304325f"
  checkout main
  merge scene_02 id:"173e0bc"

  branch scene_04
  commit id:"9b9979c"
  checkout main
  merge scene_04 id:"ca13b9f"
  branch scene_05
  commit id:"e27a0d0"
  checkout main
  merge scene_05 id:"4e4dad2"
  branch scene_06
  commit id:"e41f4d8"
  checkout main
  merge scene_06 id:"6c01b30"
  branch scene_07
  commit id:"6c09e8b"
  checkout main
  merge scene_07 id:"a37bc8b"
```
