# Отчёт по домашней работе №1: Git и Git Flow

| Поле | Значение |
|------|----------|
| Инженер | akidaitsme ([@Ak1daItsMe](https://github.com/Ak1daItsMe)) |
| Проект | TaskFlow / Platform, Sprint 0 |
| Задание | TZ-TF-01 «Онбординг в Git-репозиторий TaskFlow» |
| Окружение | Windows 11 Pro, Git 2.51.2 |

## 1. Что сдано

| Результат | Где смотреть |
|---|---|
| PR `feature/akidaitsme-intro` → `develop` с файлами в `students/akidaitsme/` | [PR #4](https://github.com/Ak1daItsMe/course-git-lab/pull/4) — ждёт ревью |
| Учебный hotfix `hotfix/akidaitsme-typo` → `main` | [PR #2](https://github.com/Ak1daItsMe/course-git-lab/pull/2) — слит, на `main` стоит тег `v1.1.0` |
| Учебный hotfix `hotfix/akidaitsme-typo` → `develop` | [PR #3](https://github.com/Ak1daItsMe/course-git-lab/pull/3) — слит |
| Домашняя работа №1: `pages/index.html`, `pages/styles.css`, этот отчёт | PR из ветки `feature/akidaitsme-hw1` → `develop` |

## 2. Базовые понятия Git

**Git и хостинг — не одно и то же.** Вся история лежит локально в папке `.git`. GitHub — это сервер с копией репозитория, веб-интерфейсом и Pull Request'ами. Коммитить и переключать ветки можно без интернета; `push` и `pull` — только с ним.

**Три зоны.** Рабочая директория (файлы на диске) → область подготовки (`git add`) → репозиторий (`git commit`). `git status` показывает, в какой зоне что находится. В снимок попадает не всё подряд, а только то, что осознанно добавлено.

**Коммит — снимок с объяснением.** Сообщение отвечает на вопрос «зачем этот снимок». Я использую префиксы Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`.

**Ветка и HEAD.** Ветка — подвижный указатель на снимок, HEAD — точка «где я сейчас». `git switch -c` создаёт ветку от текущего состояния, `git switch` переключает и меняет файлы в рабочей директории.

**`fetch` и `pull`.** `git fetch` скачивает новые снимки с сервера, но не трогает мою ветку. `git pull` — это `fetch` плюс слияние в текущую ветку.

## 3. Чем отличаются `main` и `develop`

`main` — стабильная линия, то, что «в проде». Сюда попадают только проверенные изменения, и каждый коммит в ней — выпущенная версия с тегом (`v1.0.0`, `v1.1.0`). Напрямую в `main` не коммитят: изменения приходят только из `release/*` и `hotfix/*`.

`develop` — черновик следующего релиза. Сюда через Pull Request вливаются готовые фичи, и здесь они проверяются вместе. `develop` всегда «свежее» `main`, но менее стабилен: в любой момент там может быть наполовину готовая функция.

Проще говоря: `main` можно отдавать пользователям в любой момент, а `develop` — только команде для проверки. Одна ветка на всё не годится: тогда либо в стабильную линию попадёт сырое, либо разработку придётся замораживать на время релиза.

## 4. Зачем нужны `release/*` и `hotfix/*`

**`release/*` — заморозка перед выходом.** Когда набор фич для версии собран, от `develop` создаётся релизная ветка. В неё идут только багфиксы и номер версии. Пока готовится релиз, `develop` уже принимает фичи для следующей версии — они не мешают. Затем релизная ветка вливается в `main` (с тегом) и обязательно обратно в `develop`, чтобы фиксы релиза не потерялись.

**`hotfix/*` — скорая помощь для продa.** Если баг нашли в уже выпущенной версии, чинить его в `develop` нельзя: там лежат недоделанные фичи, которые нельзя тащить в `main`. Поэтому hotfix создаётся от `main`, исправляет только одну проблему, вливается в `main` (с тегом) и затем в `develop` — иначе со следующим релизом баг вернулся бы снова.

## 5. Как проходила работа

### 5.1. Подготовка репозитория

От `main` создана ветка `develop`; обе ветки защищены на GitHub: прямой push запрещён, изменения попадают только через Pull Request. Начальное состояние помечено тегом `v1.0.0`.

```bash
git switch -c develop
git push -u origin develop
```

### 5.2. Поток фичи

Ветка `feature/akidaitsme-intro` создана от обновлённой `develop`. В ней шесть осмысленных снимков, затем Pull Request в `develop` (не в `main`).

```bash
git switch develop
git pull origin develop
git switch -c feature/akidaitsme-intro
# ... правки, git add, git commit ...
git push -u origin feature/akidaitsme-intro
# на GitHub: Pull Request feature/akidaitsme-intro -> develop
```

### 5.3. Учебный конфликт слияния

Пока ветка была в работе, в `develop` влилась параллельная правка — PR #1 из ветки `feature/akidaitsme-students-readme`. Обе ветки дописывали строки в один и тот же конец файла `students/README.md`:

| Ветка | Что добавлено в конец `students/README.md` |
|---|---|
| `feature/akidaitsme-intro` | строка студента в таблице: логин, имя, ОС |
| `feature/akidaitsme-students-readme` (уже в `develop`) | раздел «Как попасть в список» с инструкцией из трёх шагов |

При синхронизации Git остановился с сообщением `CONFLICT (content): Merge conflict in students/README.md` и показал в файле обе версии, разделённые тремя служебными строками-маркерами.

Как разрешался конфликт:

```bash
git switch feature/akidaitsme-intro
git fetch origin
git merge origin/develop        # CONFLICT в students/README.md
# правлю файл: оставляю оба изменения, удаляю строки-маркеры
git add students/README.md
git commit                       # коммит слияния
git push
```

Итог: строка студента осталась в таблице, а раздел «Как попасть в список» встал под ней. Проверка `git grep -n -E '^(<{7}|={7}|>{7})'` по ветке ничего не находит — маркеров конфликта нет.

### 5.4. Учебный hotfix

В `sandbox/hello.txt` специально оставлена опечатка. Исправление сделано не из `develop`, а от `main`:

```bash
git switch main
git pull origin main
git switch -c hotfix/akidaitsme-typo
# ... исправляю опечатку, git add, git commit ...
git push -u origin hotfix/akidaitsme-typo
```

Далее два Pull Request'а:

1. [PR #2](https://github.com/Ak1daItsMe/course-git-lab/pull/2): `hotfix/akidaitsme-typo` → `main`. После слияния на `main` поставлен тег `v1.1.0`.
2. [PR #3](https://github.com/Ak1daItsMe/course-git-lab/pull/3): `hotfix/akidaitsme-typo` → `develop`. Тот же коммит возвращён в `develop`, чтобы опечатка не вернулась со следующим релизом.

Фича из `feature/*` в `main` не попадала: hotfix-ветка создана от `main` и содержит только исправление.

## 6. Граф истории

Вывод `git log --oneline --graph --all --decorate` после hotfix'а:

```text
* b7be0be (HEAD -> feature/akidaitsme-intro) docs: NOTES.md — уточнение про маркеры конфликта
*   caa39a2 merge: разрешён конфликт в students/README.md при синхронизации с develop
|\
* | d830b32 docs: akidaitsme в списке студентов
* | 5c9e6f6 chore: пример конфигурации .env.example без секретов
* | f37fde3 docs: заметки по Git и Git Flow — NOTES.md
* | bcd3669 docs: профиль инженера akidaitsme — ABOUT.md
| | * a6c448f (develop) Merge pull request #3 from Ak1daItsMe/hotfix/akidaitsme-typo
| |/|
| * | 64076f1 Merge pull request #1 from Ak1daItsMe/feature/akidaitsme-students-readme
|/| |
| * | 4351af4 (feature/akidaitsme-students-readme) docs: инструкция по добавлению в список студентов
|/ /
| | * 5507572 (tag: v1.1.0, main) Merge pull request #2 from Ak1daItsMe/hotfix/akidaitsme-typo
| |/|
|/|/
| * bd7789d (hotfix/akidaitsme-typo) fix: опечатка в sandbox/hello.txt
|/
* 1cdb7a6 (tag: v1.0.0) chore: инициализация учебного репозитория course-git-lab
```

Что видно на графе:

- `main` ушёл вперёд только на hotfix: `1cdb7a6` (тег `v1.0.0`) → `5507572` (тег `v1.1.0`);
- `develop` получил PR #1 и hotfix (PR #3), но не получил фичу из `feature/akidaitsme-intro` — она ждёт ревью в PR #4;
- коммит слияния `caa39a2` с двумя родителями — результат разрешения конфликта.

## 7. Секреты и чистота репозитория

- `.env` внесён в `.gitignore`. Проверка: `git check-ignore -v students/akidaitsme/.env` → `.gitignore:2:.env`.
- В репозитории лежит только пример `students/akidaitsme/.env.example` без реальных значений.
- В истории нет `__pycache__`, `.venv`, бинарных дампов и файлов с секретами: все коммиты содержат только текстовые файлы.

## 8. Ответы на вопросы приёмки

| Вопрос | Ответ |
|---|---|
| Почему PR фичи нацелен на `develop`, а не на `main`? | `main` — стабильная линия. Фича должна сначала пройти ревью и проверку вместе с другими фичами в `develop`, а в `main` попасть только через релизный процесс. |
| Разница между `main` и `develop` | `main` — выпущенное и стабильное, с тегами версий. `develop` — интеграция фич следующего релиза. |
| Зачем `release/*` | Заморозить набор фич и готовить релиз, не блокируя `develop`: в релизную ветку идут только багфиксы и номер версии. |
| Зачем `hotfix/*` | Быстро исправить выпущенную версию, не таща в `main` недоделанные фичи из `develop`. |
| Что делать при конфликте слияния | Оставить правильный итоговый текст, удалить строки-маркеры, `git add`, `git commit`. |
| Какие команды опасны | `git reset --hard`, `git clean -fd`, `git push --force` — они уничтожают работу. Опубликованный снимок отменяют через `git revert`. |

## 9. Выводы

Git Flow дисциплинирует: у каждой ветки одна роль, и по истории сразу видно, откуда изменение пришло и куда должно попасть. Главный навык, который остался со мной с занятия, — не команды сами по себе, а порядок: обновил `develop` → ветка → осмысленные снимки → Pull Request в `develop` → ревью. Конфликт перестал быть страшным: это штатная ситуация, а не поломка. И я теперь всегда проверяю `git status` перед коммитом, чтобы случайно не отправить `.env` или служебные файлы.
