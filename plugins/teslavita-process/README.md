# teslavita-process — как команда Tesla Vita работает

Один скилл с правилами команды. Claude сам открывает его перед задачей Tesla Vita / Virena (по описанию в `SKILL.md`), руками вызывать не нужно.

| Раздел | О чём |
|---|---|
| 1. Команда | кто что решает, чьё слово главнее, кому что проверять |
| 1а. Virena | старшинство документов (МП, бинар, свод → ТЗ → дизайн), реестр, велнес-слова, конфиденциальность |
| 2. Перед задачей | прочитать весь контекст: Linear целиком, база знаний, код, память; спрашивать только остаток |
| 3. Linear | когда задача «сделана», In Review, кто переводит в Done, вопросы по рамкам |
| 4. Базы знаний | teslavita-kb, доступ к документам, путь фичи в клиентскую базу |
| 5. WebWellness | откуда брать логику старой программы, прибор и Денис |
| 6. Код и инфраструктура | GitHub Teslavita, PR, dev и прод, релиз, разрешения |
| 7. Принципы | Clean Architecture, без мёртвого кода, дизайн сначала макетом, пожилые пользователи |
| 8. Telegram | только чтение, отправка после подтверждения текста |
| 9. Общение | не переспрашивать, отвечать результатом |

Цифр маркетингового плана, расчётов бинара, ключей и адресов серверов в скилле нет и не должно быть.

## Установить: промт для Claude

Вставьте в Claude Code (в любой папке) и отправьте:

```text
Установи плагин Tesla Vita «как мы работаем». Выполни по очереди:
1. claude plugin marketplace add Teslavita/kb-plugin
   (если каталог teslavita уже добавлен — пропусти; если нет доступа к репозиторию — скажи мне, доступ даёт Сергей)
2. claude plugin marketplace update teslavita
3. claude plugin install teslavita-process@teslavita
4. Проверь: claude plugin list должен показать teslavita-process.
Потом скажи мне начать новую сессию, чтобы скилл подхватился.
```

То же руками:

```bash
claude plugin marketplace add Teslavita/kb-plugin
claude plugin install teslavita-process@teslavita
```

**Codex**: `codex plugin marketplace add Teslavita/kb-plugin`, затем `/plugins` → `teslavita-process`.

**claude.ai** (сайт и приложение, проекты): скачать папку `skills/teslavita-process`, запаковать в zip (в архиве — папка с `SKILL.md`), загрузить в Настройки → Возможности → Скиллы. Обновлять так же: загрузить новый zip.

## Обновить

```bash
claude plugin marketplace update teslavita && claude plugin update teslavita-process@teslavita
```

## Править правила

Только через PR в этот репозиторий: меняем `skills/teslavita-process/SKILL.md` и поднимаем `version` в `.claude-plugin/plugin.json` и `.codex-plugin/plugin.json`. Живые факты (кто что делает сейчас, номера задач, что на проде) в скилл не пишем: им место в Linear и базе знаний.
