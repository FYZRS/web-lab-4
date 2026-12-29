# Лабораторна робота №4 — Клієнтські технології Web-програмування

**Тема:** Вебформи та елементи керування.
**Виконавець:** Тарасенко Станіслав Віталійович, група ІН-42/2 (СумДУ).
**Варіант:** 9 — Гаджети та техніка (`TechCatalog`).

## Структура проєкту
```text
Lab4/
├── index.html          # Каталог із 6 карток (перенесено з ЛР3, додано посилання в підвалі)
├── details.html        # Деталі Samsung Galaxy S24 + форма відгуку та запиту на консультацію
├── about.html          # Сторінка «Про проєкт»
├── admin.html          # Таблиця елементів каталогу та форма додавання пристрою
├── admin-edit.html     # Форма редагування запису device-1 (попередньо заповнена)
├── images/             # Адаптивні зображення 400w/800w (WebP + PNG) і постер відео
├── media/              # Відеоогляд (WebM + MP4) і субтитри WebVTT
├── favicon.ico         # Піктограма сайту (16x16, 32x32, 48x48)
├── .gitignore
└── README.md
```

## Словник полів моделі пристрою (`/api/devices`)

| Поле (`name`) | Тип даних | Елемент керування | Обмеження |
| --- | --- | --- | --- |
| `id` | `string` | `<input type="hidden">` (лише редагування) | значення `device-1` |
| `title` | `string` | `<input type="text">` | `required`, `minlength="2"`, `maxlength="100"` |
| `modelCode` | `string` | `<input type="text">` | `required`, `pattern="[A-Z]{2,3}-[A-Z0-9]{3,6}"` |
| `category` | `enum` (`string`) | `<select>` (6 категорій + порожній пункт) | `required` |
| `price` | `number` | `<input type="number" inputmode="decimal">` | `required`, `min="1"`, `max="500000"`, `step="0.01"` |
| `releaseDate` | `date` (`YYYY-MM-DD`) | `<input type="date">` | `required`, `min="2020-01-01"`, `max="2027-12-31"` |
| `specs` | `string` | `<input type="text">` | `required`, `minlength="5"`, `maxlength="200"` |
| `image` | `File` | `<input type="file">` | необов’язкове, `accept="image/webp,image/png,image/jpeg"` |
| `description` | `string` | `<textarea>` | необов’язкове, `maxlength="1000"` |
| `inStock` | `boolean` | `<input type="checkbox" value="true">` | необов’язкове (відмічений → `true`, інакше не надсилається) |

## Поля форми відгуку та запиту на консультацію (`details.html#feedback`)

| Поле (`name`) | Тип | Елемент керування | Обмеження / атрибути |
| --- | --- | --- | --- |
| `reviewerName` | `string` | `<input type="text">` | `required`, `minlength="2"`, `maxlength="80"`, `autocomplete="name"` |
| `reviewerEmail` | `string` | `<input type="email">` | `required`, `autocomplete="email"` |
| `reviewerPhone` | `string` | `<input type="tel">` | необов’язкове, `autocomplete="tel"`, `pattern="\+380[0-9]{9}"` |
| `preferredCallTime` | `time` | `<input type="time">` | необов’язкове, `min="09:00"`, `max="20:00"` |
| `consultationTopic` | `string` | `<input type="text" list="topic-options">` | необов’язкове, `maxlength="100"` (`<datalist>`) |
| `rating` | `enum` (`1..5`) | 5× `<input type="radio">` у `<fieldset>` | `required` на групі |
| `comment` | `string` | `<textarea>` | необов’язкове, `minlength="10"`, `maxlength="500"` |
| `consent` | `boolean` | `<input type="checkbox" value="accepted">` | `required` |

## Примітка щодо безпеки та методів HTTP
- Усі форми у цій роботі тимчасово використовують `method="get"`, оскільки статичний сервер (Live Server / GitHub Pages) не обробляє `POST`-запити.
- Посилання на `admin.html` винесено у підвал усіх сторінок, проте це лише навчальна імітація адміністративного інтерфейсу; справжня авторизація й повторна валідація даних виконуються на сервері.

## Посилання
- **Репозиторій:** https://github.com/FYZRS/web-lab-4
- **GitHub Pages:** https://fyzrs.github.io/web-lab-4/
