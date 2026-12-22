# AGENTS.md — Клієнт сам отримує лист, коли замовлення в дорозі

Завдання DevGuide: https://devguide.com.ua/practice/order-status-email · starter v1.0.0 · категорія: automation

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `statuses`: Статуси обираються зі списку, а інші поля не запускають повідомлення.
- `once`: Повторна подія не створює додатковий лист; зміна статусу обробляється один раз.
- `templates`: Ім’я, номер та ТТН підставляються у відповідний шаблон.
- `missing`: Порожня адреса чи ТТН не призводять до помилкового надсилання.
- `journal`: Журнал пояснює результат кожної події й час.
- `dry-run`: Всі перевірки виконані без надсилання реальної пошти, доказ є.

Паспорт: `task.slug` = `order-status-email`, `task.version` = `1.0.0`.
