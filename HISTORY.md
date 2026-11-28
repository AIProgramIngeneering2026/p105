# История группы 9. Сезон 2

Снимок истории сцен на коммите [`3c74290`](https://github.com/almv9/p105/commit/3c74290). В `main` вошли серии **1 → 2 → 3 → 6**. Серия 4 осталась в [ветке Кирилла](https://github.com/almv9/p105/tree/scene/kiri11-lomakin) без PR, а [PR №6 с серией 5](https://github.com/almv9/p105/pull/6) оставался открытым. Канон фазы A зафиксирован коммитом [`d0eec22`](https://github.com/almv9/p105/commit/d0eec22).

## Чек-лист событий

**Подтверждено в issue: 2 из 11.** Отметки опираются на ссылки и пояснения в [issue группы](https://github.com/AIProgramIngeneering2026/Zadania/issues/434).

- [ ] Атомарный коммит от каждого участника. В Git есть коммиты всех шести авторов, но полный комплект подтверждений по участникам в issue на момент сверки ещё не собран.
- [x] Разрешён естественный конфликт. Александр сохранил обе записи в `canon.md` в [`ffd93a7`](https://github.com/almv9/p105/commit/ffd93a7) и описал конфликт в [личном отчёте](https://github.com/AIProgramIngeneering2026/Zadania/issues/434#issuecomment-7236519852). Илья [зафиксировал конфликт в оглавлении](https://github.com/AIProgramIngeneering2026/Zadania/issues/434#issuecomment-7236575410) при слиянии третьей серии.
- [ ] Найдена внутренняя несогласованность с указанием нарушенного сценария и коммита.
- [ ] `git bisect` с указанием рабочего, сломанного и первого проблемного коммитов.
- [ ] Зафиксировано решение по несогласованности: исправление, откат или изменение правила канона.
- [ ] `rebase` с указанием старого и нового хеша.
- [x] PR и review. [PR №2](https://github.com/almv9/p105/pull/2) влит после [Approve Александра](https://github.com/almv9/p105/pull/2#pullrequestreview-6096670366). Связь между PR, коммитом и review зафиксирована в [личном отчёте](https://github.com/AIProgramIngeneering2026/Zadania/issues/434#issuecomment-7236476028).
- [ ] `cherry-pick` исправления в `release/v0.3`.
- [ ] Тег `v0.4` и заметки к нему.
- [ ] TBD: короткая ветка с rebase на свежий `main` и быстрым слиянием. Короткая ветка первой серии влита через PR №2, отдельного rebase в её истории нет.
- [ ] GitFlow: исправление перенесено в старую релизную ветку. На момент снимка `release/v0.3` стоит на теге `v0.3`.

## Рефлексия

Больше всего пересечений возникло в `canon.md`, где авторы дополняли один и тот же раздел о реквизите. При разрешении конфликта сохранили и приглашение из первой серии, и танцевальную карточку из второй. Для этого хватило объединить две записи, объясняющее новое правило канона не понадобилось. Шестую серию влили раньше четвёртой и пятой, поэтому после их слияния нужно заново сверить переход от встречи у столба к возвращению зонта.

## Схема истории

Обычные коммиты на `main` с метками PR №1 и «серия 1» появились через squash. У них один родитель в Git, поэтому на схеме они показаны точками на `main`. Узлы с кольцом показывают merge-коммиты с двумя родителями. Надписи про серии и PR служат подписями к узлам, а `v0.3` – тег Git.

```mermaid
---
config:
  theme: base
  themeVariables:
    fontFamily: "Arial, sans-serif"
    git0: "#214c86"
    git1: "#9a7137"
    git2: "#596c35"
    git3: "#326d9e"
    git4: "#197e78"
    git5: "#2e7850"
    git6: "#77528b"
    git7: "#a14a4a"
    gitBranchLabel0: "#ffffff"
    gitBranchLabel1: "#ffffff"
    gitBranchLabel2: "#ffffff"
    gitBranchLabel3: "#ffffff"
    gitBranchLabel4: "#ffffff"
    gitBranchLabel5: "#ffffff"
    gitBranchLabel6: "#ffffff"
    gitBranchLabel7: "#ffffff"
    primaryColor: "#ffffff"
    commitLineColor: "#cbd5e1"
    commitLabelColor: "#1c2938"
    commitLabelBackground: "#f2f5f8"
    tagLabelColor: "#203049"
    tagLabelBackground: "#e8eef7"
    tagLabelBorder: "#b5c7df"
  gitGraph:
    useMaxWidth: false
    showBranches: true
    showCommitLabel: true
    rotateCommitLabel: false
---
gitGraph LR:
    commit id: "64c39dc"
    commit id: "7152014" tag: "v0.3"
    branch release/v0.3
    checkout main
    commit id: "f93024b"
    commit id: "7d12e1a"
    branch codex/p105-canon-v1
    commit id: "856a121"
    commit id: "0480f8b"
    commit id: "955f238"
    branch scene/Vearsmon
    checkout main
    commit id: "d0eec22" tag: "PR #1"
    branch scene/almv9
    commit id: "aab6e4f"
    commit id: "27e85cc"
    checkout main
    branch scene/Geratoptus
    checkout main
    branch scene/pavel
    checkout main
    branch scene/kuchin
    checkout main
    commit id: "31a9b31" tag: "серия 1"
    branch scene/kiri11-lomakin
    checkout scene/kuchin
    commit id: "cf0f934"
    checkout scene/pavel
    commit id: "f7ecd08"
    checkout scene/Geratoptus
    commit id: "8f65e4d"
    checkout scene/Vearsmon
    commit id: "e06d58b"
    checkout scene/pavel
    commit id: "32f0caf"
    commit id: "35c65e5" tag: "серия 5 · PR #6 открыт"
    checkout scene/Geratoptus
    merge main id: "ffd93a7"
    checkout main
    merge scene/Geratoptus id: "7407442" tag: "серия 2"
    checkout scene/kiri11-lomakin
    commit id: "7c6b48c" tag: "серия 4 · ветка"
    checkout scene/Vearsmon
    merge main id: "3c2f082"
    checkout main
    merge scene/Vearsmon id: "1803024" tag: "серия 3"
    checkout scene/kuchin
    merge main id: "4526a88"
    checkout main
    merge scene/kuchin id: "3c74290" tag: "серия 6"
```
