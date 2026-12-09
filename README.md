# Lively-Prose-SKILL

[Русский](#русский) · [English](#english)

## Русский

Навык Codex для написания и редактирования текстов на русском и других языках. Помогает выстроить рассказ, упростить тяжёлую фразу и сохранить голос автора. Инструкции написаны на английском, а язык результата задаёт Вы.

### Установка в Codex

Скачайте архив репозитория через **Code → Download ZIP** и распакуйте его. Создай папку `lively-prose` и помести туда `SKILL.md` из скачанного репозитория и помести папку в один из каталогов:

| Где нужен навык | Куда скопировать папку |
| --- | --- |
| В одном проекте | `.agents/skills/` в корне проекта |
| Во всех проектах пользователя | `~/.agents/skills/`, в Windows — `%USERPROFILE%\.agents\skills\` |

Если каталога ещё нет, создайте его. Для установки в проекте итоговый путь будет `.agents/skills/lively-prose/SKILL.md`. Откройте проект в Codex и наберите `$lively-prose` в поле запроса. Если навык ещё не появился в списке, перезапустите Codex. [Документация по навыкам](https://learn.chatgpt.com/docs/build-skills).

Или воспользуйтесь своим агентом, отправив ему сообщение:

> Установи скилл из репозитория https://github.com/ermachkovyu-boop/Lively-Prose-SKILL

### Пример

> $lively-prose Подготовь короткий доклад для первокурсников о работе компьютерного клуба. На примере одной вечерней смены объясни, как посетитель выбирает место и оплачивает игру.

Для вычитки приложите черновик и укажите глубину правки. Например, попросите «Исправь грамматику, сохрани мой тон» или «Сократи вступление и сделай переход к примеру понятнее».

Если ваш ИИ-сервис позволяет прикладывать документы, можно приложить [SKILL.md](SKILL.md) к запросу и попросить применить его редакторские правила.

### Лицензия

[MIT](LICENSE)

## English

Lively Prose is a Codex skill for writing and editing in Russian and other languages. It helps give a story structure, simplify an awkward sentence, and preserve the author’s voice. The skill instructions are in English. You choose the language of the finished text.

### Installation in Codex

Download the repository using **Code → Download ZIP** and extract the archive. Create a folder named `lively-prose` and put the repository’s `SKILL.md` file inside it. Copy the folder to the location that fits your setup.

| Where you want to use the skill | Where to copy the folder |
| --- | --- |
| In one project | `.agents/skills/` at the project root |
| Across all your projects | `~/.agents/skills/` or, on Windows, `%USERPROFILE%\.agents\skills\` |

Create the destination directory if needed. For a project installation, the final path should be `.agents/skills/lively-prose/SKILL.md`. Open the project in Codex and type `$lively-prose` in the prompt field. If the skill hasn’t appeared in the list yet, restart Codex. [Skills documentation](https://learn.chatgpt.com/docs/build-skills).

Alternatively, send this message to your agent:

> Install the skill from https://github.com/ermachkovyu-boop/Lively-Prose-SKILL

### Example

> $lively-prose Write a short talk for first-year students about how a PC gaming center works. Use one evening shift as an example to explain how a guest chooses a station and pays for playing time.

To have a draft edited, attach it and specify how much you want changed. For example, ask “Fix the grammar and keep my tone” or “Shorten the introduction and make the transition to the example clearer.”

If your AI service supports file attachments, you can attach [SKILL.md](SKILL.md) to your prompt and ask it to apply the editing guidelines.

### License

[MIT](LICENSE)
