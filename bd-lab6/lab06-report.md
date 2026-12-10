# Лабораторна робота №6. Робота з СУБД MongoDB та реалізація операцій

## Загальна інформація

* **Здобувач освіти:** Гринишин Микола Сергійович
* **Група:** ІПЗ-32 (ВОФК НУХТ)
* **Обраний рівень складності:** Рівень 3 (75–100 балів — «Відмінно»)
* **СУБД та інструменти:** MongoDB Community Server 9.0.9, MongoDB Shell (`mongosh` 2.14.1), MongoDB Database Tools (`mongodump` 100.20.1), VS Code
* **База даних:** `library` (система управління бібліотечним фондом)

---

## 1. Рівень 1. Встановлення MongoDB, створення колекцій, CRUD-операції та індексація

### 1.1. Встановлення та підключення до сервера MongoDB

У середовищі Windows встановлено сервер СУБД MongoDB Community Server (`9.0.9`), оболонку `mongosh` (`2.14.1`) та утиліти резервного копіювання `MongoDB Database Tools` (`100.20.1`). Виконано підключення до локального екземпляра `mongodb://127.0.0.1:27017`.

* **Скріншот:**

![Підключення до сервера MongoDB через mongosh](screenshots/image1.png)

### 1.2. Створення бази `library`, наповнення колекцій та базові CRUD-операції

Створено базу даних `library` та наповнено три колекції (`authors`, `books`, `users`) по **10 документів** у кожній із використанням вкладених об'єктів (`publisher`, `profile`) і масивів (`awards`, `genres`, `borrowed_books`). Також виконано повний цикл базових операцій **CRUD** (`insertOne`, `find`, `updateOne` з `$push` та `$inc`, `deleteMany`) і порівняно план виконання запиту до та після створення трьох індексів.

~~~javascript
db = db.getSiblingDB("library");
db.dropDatabase();

// Наповнення колекцій authors, books, users (по 10 документів)
db.authors.insertMany([
  { name: "Taras Shevchenko", birth_year: 1814, death_year: 1861, nationality: "Ukrainian", awards: ["Academician"], biography: "Famous Ukrainian poet and artist" },
  { name: "Lesya Ukrainka", birth_year: 1871, death_year: 1913, nationality: "Ukrainian", awards: ["Classic"], biography: "Prominent Ukrainian writer and poet" },
  { name: "Ivan Franko", birth_year: 1856, death_year: 1916, nationality: "Ukrainian", awards: ["PhD"], biography: "Writer, poet, publicist and translator" },
  { name: "Mykhailo Kotsiubynsky", birth_year: 1864, death_year: 1913, nationality: "Ukrainian", awards: [], biography: "Ukrainian modernist writer" },
  { name: "Panas Myrny", birth_year: 1849, death_year: 1920, nationality: "Ukrainian", awards: [], biography: "Ukrainian realist writer" },
  { name: "Hryhorii Kvitka-Osnovianenko", birth_year: 1778, death_year: 1843, nationality: "Ukrainian", awards: [], biography: "Founder of modern Ukrainian prose" },
  { name: "Vasyl Stefanyk", birth_year: 1871, death_year: 1936, nationality: "Ukrainian", awards: [], biography: "Master of psychological novella" },
  { name: "Ivan Bahrianyi", birth_year: 1906, death_year: 1963, nationality: "Ukrainian", awards: ["Shevchenko Prize"], biography: "Author of Tiger Trappers" },
  { name: "Olha Kobylianska", birth_year: 1863, death_year: 1942, nationality: "Ukrainian", awards: [], biography: "Modernist writer from Bukovyna" },
  { name: "Valerian Pidmohylny", birth_year: 1901, death_year: 1937, nationality: "Ukrainian", awards: [], biography: "Urbanist prose writer" }
]);

db.books.insertMany([
  { title: "Kobzar", author: "Taras Shevchenko", publication_year: 1840, pages: 238, isbn: "978-966-03-4421-6", genres: ["poetry", "romanticism"], available: true, publisher: { city: "St. Petersburg", edition: 1 }, description: "Collection of poems by Taras Shevchenko" },
  { title: "The Forest Song", author: "Lesya Ukrainka", publication_year: 1911, pages: 128, isbn: "978-966-03-3918-2", genres: ["drama", "fantasy", "romanticism"], available: true, publisher: { city: "Kyiv", edition: 3 }, description: "Poetic play about love between Mavka and Lukash" },
  { title: "Zakhar Berkut", author: "Ivan Franko", publication_year: 1883, pages: 256, isbn: "978-966-03-6127-5", genres: ["novel", "historical"], available: false, publisher: { city: "Lviv", edition: 2 }, description: "Historical novel about Carpathian mountain warriors" },
  { title: "Shadows of Forgotten Ancestors", author: "Mykhailo Kotsiubynsky", publication_year: 1911, pages: 96, isbn: "978-966-03-5214-3", genres: ["novella", "romanticism", "modernism"], available: true, publisher: { city: "Kyiv", edition: 4 }, description: "Love story in the Carpathian mountains" },
  { title: "Do Oxen Low When Mangers Are Full", author: "Panas Myrny", publication_year: 1880, pages: 384, isbn: "978-966-03-4856-6", genres: ["novel", "realism"], available: true, publisher: { city: "Geneva", edition: 1 }, description: "Social psychological novel about peasant life" },
  { title: "The Witch of Konotop", author: "Hryhorii Kvitka-Osnovianenko", publication_year: 1837, pages: 112, isbn: "978-966-03-3762-1", genres: ["novella", "mysticism", "satire"], available: true, publisher: { city: "Kharkiv", edition: 2 }, description: "Satirical fantasy story about captain Zabryokha" },
  { title: "The Stone Cross", author: "Vasyl Stefanyk", publication_year: 1900, pages: 48, isbn: "978-966-03-5427-7", genres: ["short story", "realism"], available: true, publisher: { city: "Lviv", edition: 1 }, description: "Psychological story about emigration" },
  { title: "Tiger Trappers", author: "Ivan Bahrianyi", publication_year: 1944, pages: 416, isbn: "978-966-03-3527-6", genres: ["novel", "adventure"], available: true, publisher: { city: "Lviv", edition: 5 }, description: "Adventure novel about survival and freedom" },
  { title: "Earth", author: "Olha Kobylianska", publication_year: 1902, pages: 312, isbn: "978-966-03-4567-4", genres: ["novella", "modernism"], available: false, publisher: { city: "Chernivtsi", edition: 2 }, description: "Story about the power of land over people" },
  { title: "The City", author: "Valerian Pidmohylny", publication_year: 1928, pages: 288, isbn: "978-966-03-7112-8", genres: ["novel", "modernism", "urban"], available: true, publisher: { city: "Kharkiv", edition: 3 }, description: "First Ukrainian urban novel about Stepan Radchenko" }
]);

db.users.insertMany([
  { username: "ivan_petrov", email: "ivan.petrov@email.com", registration_date: new Date("2025-01-15"), borrowed_books: ["Kobzar", "Shadows of Forgotten Ancestors"], status: "active", profile: { city: "Lutsk", age: 21 } },
  { username: "maria_kovalenko", email: "maria.kovalenko@email.com", registration_date: new Date("2025-02-20"), borrowed_books: ["The Forest Song"], status: "active", profile: { city: "Lviv", age: 19 } },
  { username: "oleksandr_sydorov", email: "alex.sydorov@email.com", registration_date: new Date("2025-03-10"), borrowed_books: [], status: "active", profile: { city: "Kyiv", age: 24 } },
  { username: "anna_melnyk", email: "anna.melnyk@email.com", registration_date: new Date("2025-04-05"), borrowed_books: ["Do Oxen Low When Mangers Are Full"], status: "active", profile: { city: "Lutsk", age: 20 } },
  { username: "dmytro_bondar", email: "dmytro.bondar@email.com", registration_date: new Date("2025-05-28"), borrowed_books: ["Zakhar Berkut"], status: "suspended", profile: { city: "Rivne", age: 27 } },
  { username: "olena_kravchuk", email: "olena.kravchuk@email.com", registration_date: new Date("2025-06-12"), borrowed_books: ["Tiger Trappers", "The City"], status: "active", profile: { city: "Kyiv", age: 22 } },
  { username: "maksym_shevchuk", email: "maksym.shevchuk@email.com", registration_date: new Date("2025-07-01"), borrowed_books: ["The Stone Cross"], status: "active", profile: { city: "Ternopil", age: 18 } },
  { username: "sofia_tkachenko", email: "sofia.tkachenko@email.com", registration_date: new Date("2025-08-19"), borrowed_books: ["Earth"], status: "active", profile: { city: "Chernivtsi", age: 23 } },
  { username: "artem_moroz", email: "artem.moroz@email.com", registration_date: new Date("2025-09-14"), borrowed_books: [], status: "inactive", profile: { city: "Kharkiv", age: 30 } },
  { username: "daryna_lysenko", email: "daryna.lysenko@email.com", registration_date: new Date("2025-10-03"), borrowed_books: ["The Witch of Konotop", "The Forest Song"], status: "active", profile: { city: "Lutsk", age: 21 } }
]);

// CRUD-операції (Create, Update, Delete)
db.books.insertOne({ title: "Temp Guide", author: "Test Author", publication_year: 2020, pages: 100, isbn: "978-966-03-9999-9", genres: ["guide"], available: false, temp: true });
db.books.updateOne({ title: "The Forest Song" }, { $push: { ratings: { user: "ivan_petrov", score: 5, date: new Date() } }, $inc: { views: 1 } });
db.books.deleteMany({ temp: true });

// Порівняння плану виконання до та після створення 3 індексів
var before = db.books.find({ author: "Ivan Franko" }).explain("executionStats");
print("Stage:", before.queryPlanner.winningPlan.stage, "| Docs:", before.executionStats.totalDocsExamined);

db.books.createIndex({ author: 1 });
db.books.createIndex({ publication_year: -1, pages: 1 });
db.books.createIndex({ isbn: 1 }, { unique: true });

var after = db.books.find({ author: "Ivan Franko" }).explain("executionStats");
print("Stage:", after.queryPlanner.winningPlan.inputStage.stage, "| Docs:", after.executionStats.totalDocsExamined);
~~~

* **Результат:** перевірка підтвердила наявність рівно 10 документів у кожній колекції (`Authors: 10 Books: 10 Users: 10`); вставка, оновлення (`matchedCount: 1, modifiedCount: 1`) та видалення (`deletedCount: 1`) виконані коректно; пошук перейшов із повного сканування колекції (`COLLSCAN`, переглянуто 10 документів) на точковий пошук за індексом (`IXSCAN`, переглянуто 1 документ).
* **Скріншот:**

![Перевірка кількості документів, CRUD-операцій та порівняння COLLSCAN і IXSCAN](screenshots/image2.png)

---

## 2. Рівень 2. Логічні оператори, агрегаційний pipeline, текстовий пошук, `$lookup` та представлення

### 2.1. Складні вибірки та агрегація за категоріями

Реалізовано фільтрацію з комбінацією операторів `$and`, `$or`, `$in` і регулярного виразу `$regex`, а також конвеєр агрегації (`$unwind` → `$group` → `$sort`) для підрахунку книг і середньої кількості сторінок у розрізі жанрів.

~~~javascript
// Складний пошук із логічними операторами
db.books.find({
  $and: [
    { available: true },
    { $or: [ { genres: { $in: ["poetry", "drama"] } }, { title: { $regex: /Shadows/i } } ] }
  ]
}, { title: 1, author: 1, genres: 1, _id: 0 });

// Агрегаційний pipeline за жанрами
db.books.aggregate([
  { $unwind: "$genres" },
  { $group: { _id: "$genres", count: { $sum: 1 }, avg_pages: { $avg: "$pages" } } },
  { $sort: { count: -1 } }
]);
~~~

* **Результат:** вибірка повернула 3 доступні книги за заданими критеріями (`Kobzar`, `The Forest Song`, `Shadows of Forgotten Ancestors`), а агрегаційний pipeline згрупував усі жанри за кількістю книг (лідер — `novel`: 4 книги, середня кількість сторінок — 336).
* **Скріншоти:**

![Вибірка з використанням логічних операторів $and,$or, $in,$regex](screenshots/image3.png)

![Агрегаційний pipeline: групування та підрахунок книг за жанрами](screenshots/image4.png)

### 2.2. Повнотекстовий пошук із `text`-індексом

Створено текстовий індекс за полями `title` та `description` і виконано пошук із ранжуванням результатів за коефіцієнтом релевантності (`$meta: "textScore"`).

~~~javascript
db.books.createIndex({ title: "text", description: "text" });

db.books.find(
  { $text: { $search: "love Carpathian" } },
  { title: 1, score: { $meta: "textScore" }, _id: 0 }
).sort({ score: { $meta: "textScore" } });
~~~

* **Результат:** найвищий рейтинг релевантності (`score: 1.25`) отримала книга `Shadows of Forgotten Ancestors`, оскільки в її описі присутні обидва пошукові слова; книги `The Forest Song` та `Zakhar Berkut` отримали `score: 0.6`.
* **Скріншот:**

![Текстовий пошук із ранжуванням за textScore](screenshots/image5.png)

### 2.3. Об'єднання колекцій (`$lookup`) та створення представлення (`createView`)

Виконано зв'язування колекцій `books` та `authors` за полем `author_id` через оператор `$lookup` (аналог `LEFT JOIN` у реляційних БД), а також створено представлення `v_available_books` для фільтрації доступних книг.

~~~javascript
// Прив'язка author_id та об'єднання через $lookup
db.authors.find().forEach(a => db.books.updateMany({ author: a.name }, { $set: { author_id: a._id } }));

db.books.aggregate([
  { $lookup: { from: "authors", localField: "author_id", foreignField: "_id", as: "author_info" } },
  { $unwind: "$author_info" },
  { $project: { title: 1, "author_info.name": 1, "author_info.birth_year": 1, publication_year: 1, _id: 0 } },
  { $limit: 5 }
]);

// Створення представлення та запит до нього
db.createView("v_available_books", "books", [
  { $match: { available: true } },
  { $project: { title: 1, author: 1, publication_year: 1, pages: 1, _id: 0 } }
]);

db.v_available_books.find({ publication_year: { $lt: 1900 } });
~~~

* **Результат:** `$lookup` об'єднав інформацію про книги з роками народження авторів, а запит до представлення `v_available_books` повернув 3 доступні книги XIX століття (`Do Oxen Low When Mangers Are Full`, `Kobzar`, `The Witch of Konotop`).
* **Скріншот:**

![Об'єднання колекцій через $lookup та вибірка з представлення v_available_books](screenshots/image6.png)

---

## 3. Рівень 3. Валідація JSON Schema, геопросторові запити, версіонування та резервне копіювання

### 3.1. Валідація JSON Schema, геоіндекс `2dsphere` та система версіонування

1. **Валідація схеми (`collMod` + `$jsonSchema`):** для колекції `books` встановлено суворий рівень перевірки (`validationLevel: "strict"`) на обов'язкові поля та допустимий діапазон року видання (`1000..2100`); спроба вставити документ із роком `3000` була відхилена із помилкою `Document failed validation`.
2. **Геопросторовий індекс (`2dsphere`):** створено колекцію філій бібліотеки `branches` із координатами GeoJSON у Луцьку та Львові; запит `$near` у радіусі 5 км від центру Луцька знайшов найближчу філію `Central Library Lutsk`.
3. **Версіонування документів:** реалізовано збереження попереднього знімка документа в колекцію `book_versions` перед оновленням кількості сторінок книги `Kobzar` та інкрементом номера версії.

~~~javascript
// 1. Валідація схеми
db.runCommand({
  collMod: "books",
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "author", "publication_year", "available"],
      properties: {
        title: { bsonType: "string", minLength: 1 },
        author: { bsonType: "string", minLength: 1 },
        publication_year: { bsonType: "int", minimum: 1000, maximum: 2100 },
        available: { bsonType: "bool" }
      }
    }
  },
  validationLevel: "strict"
});

// 2. Геопросторовий індекс та пошук поруч
db.branches.insertMany([
  { name: "Central Library Lutsk", location: { type: "Point", coordinates: [25.3254, 50.7472] } },
  { name: "Scientific Library Lviv", location: { type: "Point", coordinates: [24.0297, 49.8397] } }
]);
db.branches.createIndex({ location: "2dsphere" });
db.branches.find({
  location: { $near: { $geometry: { type: "Point", coordinates: [25.32, 50.75] }, $maxDistance: 5000 } }
});

// 3. Збереження історії версій документа
var book = db.books.findOne({ title: "Kobzar" });
db.book_versions.insertOne({ book_id: book._id, version: 1, snapshot: book, updated_at: new Date() });
db.books.updateOne({ _id: book._id }, { $set: { pages: 250 }, $inc: { version: 1 } });
~~~

* **Скріншот:**

![Валідація JSON Schema, геопросторовий запит 2dsphere та версіонування документів](screenshots/image7.png)

### 3.2. Особливості повнотекстового пошуку українською мовою

Вбудований індекс типу `text` у MongoDB Community Edition не містить морфологічного стеммера для української мови (підтримуються лише англійська, іспанська, німецька, французька та низка інших мов). Тому для українськомовних текстів при створенні індексу вказують `{ default_language: "none" }` — це вимикає помилковий англійський стемінг і виконує точну токенізацію слів. Для повноцінної морфології української мови (пошуку різних відмінків одного слова, як-от «Карпати» / «Карпатах») у промислових рішеннях застосовують **MongoDB Atlas Search** з аналізатором `lucene.ukrainian` або попередню лематизацію ключових слів на рівні бекенду.

### 3.3. Автоматизоване резервне копіювання (`mongodump`)

У командному рядку PowerShell виконано повне резервне копіювання бази даних `library` у бінарний формат BSON за допомогою утиліти `mongodump`:

~~~powershell
mongodump --db library --out C:\Users\miklo\library_backup
~~~

* **Результат:** створено резервні копії всіх 5 колекцій (`users.bson` — 10 документів, `books.bson` — 10 документів, `authors.bson` — 10 документів, `branches.bson` — 2 документи, `book_versions.bson` — 1 документ) разом із файлами метаданих `*.metadata.json`.
* **Скріншот:**

![Створення резервної копії бази даних library утилітою mongodump](screenshots/image8.png)

### 3.4. Порівняльний аналіз реляційного та документного підходів для предметної області «Бібліотека»

Для бібліотечної системи вибір між реляційною СУБД (PostgreSQL) та документо-орієнтованою (MongoDB) визначається структурою даних і характером навантаження:

| Критерій порівняння | Реляційний підхід (PostgreSQL) | Документний підхід (MongoDB) |
| :--- | :--- | :--- |
| **Модель зберігання** | Нормалізовані таблиці (`books`, `authors`, `genres`, зв'язувальна таблиця `book_genres` для зв'язку N:M) | Денормалізовані BSON-документи в колекції `books` із масивами жанрів `genres: [...]` та вкладеним об'єктом `publisher` |
| **Отримання картки книги** | Потребує об'єднання 3–4 таблиць через `JOIN` | Виконується одним точковим запитом `db.books.findOne()` без `JOIN` |
| **Гнучкість атрибутів** | Зміна структури (додавання специфічних полів для аудіокниг чи журналів) потребує міграції `ALTER TABLE` або EAV-таблиць | Документи в одній колекції можуть мати різний набір полів без зміни схеми |
| **Цілісність даних** | Жорсткі зовнішні ключі (`FOREIGN KEY`), каскадні обмеження та суворі типи даних | Гнучка валідація через `$jsonSchema` на рівні колекції; контроль посилальної цілісності покладається на застосунок \vert{} \vert{} **Транзакції та видача книг** \vert{} Нативні ACID-транзакції для одночасного списання примірника та запису в формуляр читача \vert{} Багатодокументні ACID-транзакції підтримуються в Replica Set, але вимагають додаткових накладних витрат \vert{} \vert{} **Масштабування** \vert{} Переважно вертикальне (нарощування ресурсів одного сервера) \vert{} Нативне горизонтальне масштабування (Sharding) та реплікація (Replica Set) \vert{}  **Висновок щодо архітектури:** для електронного каталогу бібліотеки з різнорідними описами видань, тегами, відгуками та високим навантаженням на читання оптимальним є **документний підхід (MongoDB)** завдяки швидкій вибірці агрегованих об'єктів та гнучкості схеми. Для фінансового обліку штрафів, інвентаризації примірників та суворих транзакцій видачі/повернення доцільнішим є **реляційний підхід (PostgreSQL)**.  ---  ## 4. Відповіді на контрольні запитання  1. **У чому полягають основні відмінності між реляційними та документо-орієнтованими базами даних? Коли доцільно використовувати кожен підхід?** * Реляційні БД зберігають дані у вигляді жорстко типізованих таблиць із рядками та стовпцями, поєднаних зовнішніми ключами, і використовують мову SQL. Документо-орієнтовані БД зберігають дані у вигляді самодостатніх ієрархічних документів (JSON/BSON) без обов'язкової єдиної схеми. Реляційний підхід доцільний для фінансових і транзакційних систем із суворою цілісністю (банкінг, ERP), а документний — для каталогів товарів/контенту, систем аналітики логів, профілів користувачів і проєктів зі швидкою еволюцією структури даних.  2. **Що таке BSON і чим він відрізняється від JSON? Які переваги надає використання BSON у MongoDB?** * **BSON (Binary JSON)** — це бінарне представлення JSON-подібних документів. На відміну від текстового JSON, BSON зберігає довжину полів і тип кожного значення, що дозволяє рушію MongoDB швидко пропускати непотрібні поля під час сканування без повного парсингу тексту, а також підтримує додаткові типи даних: `ObjectId`, `Date`, `Int32`/`Int64`, `Decimal128`, `BinData`.  3. **Поясніть концепцію денормалізації в контексті NoSQL баз даних. Які переваги та недоліки цього підходу?** * Денормалізація — це свідоме об'єднання пов'язаних даних в одному документі (через вкладені об'єкти або масиви) замість розбиття на окремі таблиці. *Переваги:* миттєве читання всіх даних за одну операцію вводу-виводу без дорогих операцій `JOIN`. *Недоліки:* дублювання даних, збільшення обсягу дискового простору та необхідність оновлювати кілька документів при зміні дубльованого атрибута (наприклад, імені автора).  4. **Як працює агрегаційний pipeline в MongoDB? Опишіть основні етапи та їх призначення.** * Агрегаційний pipeline працює як конвеєр обробки даних: документи колекції послідовно проходять через масив етапів (stages), де вихід одного етапу стає входом для наступного. Основні етапи: `$match` (фільтрація документів), `$unwind` (розгортання масиву в окремі документи), `$group` (групування та обчислення агрегатів `$sum`, `$avg`, `$min`, `$max`), `$project` (вибір і трансформація полів), `$sort` (сортування), `$limit` (обмеження вибірки) та `$lookup` (об'єднання з іншою колекцією).

5. **Що таке індекси в MongoDB і як вони впливають на продуктивність запитів? Які типи індексів підтримує MongoDB?**
   * Індекси — це спеціальні B-tree структури даних, які зберігають упорядковану вибірку значень полів із посиланнями на документи, дозволяючи уникнути повного сканування колекції (`COLLSCAN`) і перейти до індексного пошуку (`IXSCAN`). MongoDB підтримує однопольні (Single Field), складені (Compound), багатоключові (Multikey — для масивів), унікальні (Unique), текстові (`text`), геопросторові (`2dsphere`, `2d`), хешовані (`hashed`) та TTL-індекси (автоматичне видалення застарілих документів).

6. **Поясніть різницю між операторами `updateOne`, `updateMany` та `replaceOne`. Коли використовувати кожен з них?**
   * `updateOne` змінює лише перший документ, що відповідає фільтру, за допомогою операторів модифікації (`$set`, `$inc`, `$push`), зберігаючи решту полів. `updateMany` застосовує ці оператори до всіх документів, що підпадають під умову. `replaceOne` повністю перезаписує весь документ (крім `_id`) новим об'єктом — його використовують, коли потрібно замінити структуру документа цілком.  7. **Що таке валідація схеми в MongoDB і як вона реалізується через JSON Schema?** * Валідація схеми дозволяє задати правила перевірки структури, обов'язкових полів (`required`), типів даних (`bsonType`) та діапазонів значень (`minimum`, `maximum`, `pattern`) при вставці або оновленні документів. Вона налаштовується параметром `validator: { $jsonSchema: { ... } }` під час створення колекції (`createCollection`) або модифікації існуючої командою `collMod`.

8. **Як реалізувати зв'язки між документами в MongoDB? Порівняйте підходи з вбудованими документами та посиланнями.**
   * Зв'язки реалізуються двома способами: *вбудовуванням (Embedded Documents)*, коли дочірні дані зберігаються всередині батьківського документа (ідеально для зв'язків «один-до-одного» та «один-до-багатьох» з невеликою кількістю елементів, забезпечує атомарність і швидке читання), та *посиланнями (References)*, коли зберігається `_id` пов'язаного документа з іншої колекції (використовується для зв'язків «багато-до-багатьох» або великих масивів даних, об'єднується через `$lookup`).  9. **Що таке текстовий індекс і як він використовується для повнотекстового пошуку?** * Текстовий індекс (`{ field: "text" }`) індексує окремі слова (токени) у рядкових полях або масивах рядків, відкидаючи стоп-слова та зводячи слова до базової форми (стемінг). Пошук виконується оператором `$text: { $search: "..." }`, а ступінь відповідності документа запиту можна отримати й відсортувати за допомогою метаданих `{ $meta: "textScore" }`.

10. **Опишіть стратегії масштабування MongoDB. Що таке sharding і реплікація?**
    * **Реплікація (Replica Set)** — це синхронізація однакових копій даних між кількома серверами (один вузол `Primary` приймає запис, а вузли `Secondary` реплікують журнал операцій `oplog`); забезпечує відмовостійкість (автоматичний вибір нового Primary при збої) та розподіл навантаження на читання. **Шардинг (Sharding)** — це горизонтальне масштабування, при якому велика колекція розбивається на фрагменти (чанки) за ключем шардування (`shard key`) і розподіляється між кількома незалежними серверами (шардами) через маршрутизатор `mongos`.

---

## 5. Висновки

У ході виконання лабораторної роботи №6 було опановано принципи роботи з документо-орієнтованою NoSQL СУБД MongoDB на прикладі бази даних бібліотеки `library`. Налаштовано середовище розробки (`mongod`, `mongosh`, `mongodump`), створено колекції `authors`, `books` та `users` із вкладеними структурами та масивами, виконано базові CRUD-операції та доведено ефективність індексування шляхом аналізу планів виконання (`COLLSCAN` → `IXSCAN`). Реалізовано складні вибірки, агрегаційний pipeline, повнотекстовий пошук із оцінкою релевантності, об'єднання колекцій через `$lookup` та представлення (`View`). На третьому рівні впроваджено валідацію через JSON Schema, геопросторовий індекс `2dsphere`, механізм версіонування документів, автоматизоване резервне копіювання утилітою `mongodump` та виконано порівняльний аналіз документо-орієнтованого й реляційного підходів.