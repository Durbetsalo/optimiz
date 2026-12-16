# Практические работы (PHP, SQL, JavaScript)

Решения, исходный код и ответы на теоретические вопросы по практическим работам №9–15.

## Содержание
- [Практическая работа 9 (PHP: Алгоритмы и структуры данных)](#практическая-работа-9-php-алгоритмы-и-структуры-данных)
- [Практическая работа 10 (Кэширование в PHP и HTTP)](#практическая-работа-10-кэширование-в-php-и-http)
- [Практическая работа 12 — Вариант 1 (Оптимизация SQL)](#практическая-работа-12--вариант-1-оптимизация-sql)
- [Практическая работа 12 — Вариант 2 (Основы SQL)](#практическая-работа-12--вариант-2-основы-sql)
- [Практическая работа 13 (SPA «To-Do List» и оптимизация DOM)](#практическая-работа-13-spa-to-do-list-и-оптимизация-dom)
- [Практическая работа 14 (Архитектура, Event Loop, Память, Async)](#практическая-работа-14-архитектура-event-loop-память-async)
- [Практическая работа 15 (V8, JIT, Скрытые классы, Потоки, Service Workers)](#практическая-работа-15-v8-jit-скрытые-классы-потоки-service-workers)

---

## Практическая работа 9 (PHP: Алгоритмы и структуры данных)

### Часть 1. Теория

**1.1. Оценка сложности алгоритмов:**
1. `O(n)` — один цикл от `0` до `$n`.
2. `O(n²)` — вложенный цикл, оба идут до `$n`.
3. `O(1)` — прямое обращение к элементу массива по индексу.
4. `O(n)` — в худшем случае (если элемента `777` нет или он в конце) пройдёт весь массив.

**1.2. Соответствие структур и свойств:**
* Массив PHP — **B** (Быстрый доступ по индексу)
* Связанный список — **A** (Быстрая вставка в начало)
* SplStack — **C** (Принцип LIFO)
* SplQueue — **D** (Принцип FIFO)

### Часть 2. Практические задания

**2.1. `search.php` (Линейный и бинарный поиск):**
```php
<?php
$arr = range(1, 1000000);
$target = 999999;

function linearSearch(array $arr, int $target): int {
    foreach ($arr as $i => $val) {
        if ($val === $target) return $i;
    }
    return -1;
}

function binarySearch(array $arr, int $target): int {
    $low = 0;
    $high = count($arr) - 1;
    while ($low <= $high) {
        $mid = intdiv($low + $high, 2);
        if ($arr[$mid] === $target) return $mid;
        if ($arr[$mid] < $target) $low = $mid + 1;
        else $high = $mid - 1;
    }
    return -1;
}

$start = microtime(true);
linearSearch($arr, $target);
echo "Линейный поиск: " . (microtime(true) - $start) . " сек\n";

$start = microtime(true);
binarySearch($arr, $target);
echo "Бинарный поиск: " . (microtime(true) - $start) . " сек\n";
```
> Бинарный поиск выполняется быстрее линейного в тысячи раз.

**2.2. Операции с массивами (`array_ops.php`):**
```php
<?php
$arr1 = [];
$start = microtime(true);
for ($i = 0; $i < 100000; $i++) {
    $arr1[] = $i; // O(1)
}
echo "В конец: " . (microtime(true) - $start) . " сек\n";

$arr2 = [];
$start = microtime(true);
for ($i = 0; $i < 100000; $i++) {
    array_unshift($arr2, $i); // O(n) — сдвигает все элементы
}
echo "В начало (array_unshift): " . (microtime(true) - $start) . " сек\n";
```
> Добавление в конец занимает миллисекунды, а в начало — несколько секунд из-за переиндексации и сдвига всех элементов на каждом шаге.

**2.3. Связанный список (`linked_list.php`):**
```php
<?php
class Node {
    public $value;
    public ?Node $next = null;
    public function __construct($value) {
        $this->value = $value;
    }
}

class LinkedList {
    private ?Node $head = null;

    public function append($value): void {
        $newNode = new Node($value);
        if ($this->head === null) {
            $this->head = $newNode;
            return;
        }
        $curr = $this->head;
        while ($curr->next !== null) {
            $curr = $curr->next;
        }
        $curr->next = $newNode;
    }

    public function prepend($value): void {
        $newNode = new Node($value);
        $newNode->next = $this->head;
        $this->head = $newNode;
    }

    public function find($value): ?Node {
        $curr = $this->head;
        while ($curr !== null) {
            if ($curr->value === $value) return $curr;
            $curr = $curr->next;
        }
        return null;
    }

    public function delete($value): void {
        if ($this->head === null) return;
        if ($this->head->value === $value) {
            $this->head = $this->head->next;
            return;
        }
        $curr = $this->head;
        while ($curr->next !== null) {
            if ($curr->next->value === $value) {
                $curr->next = $curr->next->next;
                return;
            }
            $curr = $curr->next;
        }
    }
}

$list = new LinkedList();
$list->append(10);
$list->append(20);
$list->prepend(5);
$list->delete(20);
var_dump($list->find(10)); // Node(10)
var_dump($list->find(20)); // null
```

### Часть 3. Практика по SPL

**3.1, 3.2, 3.3 (`spl.php`):**
```php
<?php
// 3.1 SplStack (LIFO)
$stack = new SplStack();
for ($i = 1; $i <= 5; $i++) $stack->push($i);
echo "Стек: ";
while (!$stack->isEmpty()) echo $stack->pop() . " "; // Порядок: 5 4 3 2 1
echo "\n";

// 3.2 SplQueue (FIFO)
$queue = new SplQueue();
$queue->enqueue("task1");
$queue->enqueue("task2");
$queue->enqueue("task3");
echo "Очередь: ";
while (!$queue->isEmpty()) echo $queue->dequeue() . " "; // Порядок: task1 task2 task3
echo "\n";

// 3.3 SplPriorityQueue
$q = new SplPriorityQueue();
$q->insert("Low priority", 1);
$q->insert("High priority", 10);
$q->insert("Medium priority", 5);
echo "Приоритеты:\n";
while (!$q->isEmpty()) echo $q->extract() . "\n";
// Выведет: High priority, Medium priority, Low priority
```

**3.4. Собственная очередь с приоритетом (`MyPriorityQueue` на мин-куче):**
```php
<?php
class MyPriorityQueue {
    private array $heap = [];

    public function insert($value, int $priority): void {
        $this->heap[] = ['value' => $value, 'priority' => $priority];
        $this->siftUp(count($this->heap) - 1);
    }

    public function peek() {
        return $this->heap[0]['value'] ?? null;
    }

    public function extractMin() {
        if (empty($this->heap)) return null;
        $min = $this->heap[0]['value'];
        $last = array_pop($this->heap);
        if (!empty($this->heap)) {
            $this->heap[0] = $last;
            $this->siftDown(0);
        }
        return $min;
    }

    private function siftUp(int $i): void {
        while ($i > 0) {
            $parent = intdiv($i - 1, 2);
            if ($this->heap[$i]['priority'] >= $this->heap[$parent]['priority']) break;
            [$this->heap[$i], $this->heap[$parent]] = [$this->heap[$parent], $this->heap[$i]];
            $i = $parent;
        }
    }

    private function siftDown(int $i): void {
        $n = count($this->heap);
        while (true) {
            $smallest = $i;
            $left = 2 * $i + 1;
            $right = 2 * $i + 2;
            if ($left < $n && $this->heap[$left]['priority'] < $this->heap[$smallest]['priority']) $smallest = $left;
            if ($right < $n && $this->heap[$right]['priority'] < $this->heap[$smallest]['priority']) $smallest = $right;
            if ($smallest === $i) break;
            [$this->heap[$i], $this->heap[$smallest]] = [$this->heap[$smallest], $this->heap[$i]];
            $i = $smallest;
        }
    }
}
```

**3.5. Задача про оптимизацию:**
* **Сложность:** `O(n)` (где `n` — количество пользователей в `$users`).
* **Способ оптимизации:** Использовать `array_filter($users, fn($u) => $u['age'] > 18)` (выполняется на уровне C быстрее цикла PHP) либо фильтровать данные заранее в SQL-запросе (`WHERE age > 18`), чтобы не загружать лишние записи в оперативную память.
* **Когда использовать `SplFixedArray`:** Когда заранее известен фиксированный размер массива, индексы только целочисленные (`0..N-1`) и важна экономия оперативной памяти (расходует в 2–3 раза меньше RAM, чем стандартный PHP-массив, который внутри реализован как хеш-таблица).

---

## Практическая работа 10 (Кэширование в PHP и HTTP)

### Структура проекта
```text
project/
 ├── index.php
 ├── cache.php
 ├── style.css
 ├── css.php
 └── cache/
```

### Задания 1–3. Файловый кэш

**`project/cache.php`:**
```php
<?php
define('CACHE_DIR', __DIR__ . '/cache/');

function cache_get(string $key, int $ttl) {
    $file = CACHE_DIR . md5($key) . '.cache';
    if (!file_exists($file)) {
        return null;
    }
    if (time() - filemtime($file) > $ttl) {
        unlink($file);
        return null;
    }
    $content = file_get_contents($file);
    return json_decode($content, true);
}

function cache_set(string $key, $data): void {
    if (!is_dir(CACHE_DIR)) {
        mkdir(CACHE_DIR, 0777, true);
    }
    $file = CACHE_DIR . md5($key) . '.cache';
    file_put_contents($file, json_encode($data, JSON_UNESCAPED_UNICODE));
}
```

**`project/index.php`:**
```php
<?php
require_once __DIR__ . '/cache.php';

$key = 'products_list';
$ttl = 30; // секунд

$products = cache_get($key, $ttl);

if ($products === null) {
    echo "Без кэша<br>";
    usleep(300000); // Имитация тяжёлой операции (0.3 сек)
    $products = ['Ноутбук', 'Смартфон', 'Наушники'];
    cache_set($key, $products);
} else {
    echo "Из кэша<br>";
}

print_r($products);
```

### Задания 4–6. HTTP-кэширование

**`project/style.css`:**
```css
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f9;
}
```

**`project/css.php`:**
```php
<?php
$file = __DIR__ . '/style.css';

if (!file_exists($file)) {
    http_response_code(404);
    exit;
}

$lastModified = gmdate('D, d M Y H:i:s', filemtime($file)) . ' GMT';
$etag = '"' . md5_file($file) . '"';

header('Content-Type: text/css; charset=utf-8');
header('Cache-Control: max-age=3600, public');
header('Last-Modified: ' . $lastModified);
header('ETag: ' . $etag);

if (
    (isset($_SERVER['HTTP_IF_NONE_MATCH']) && trim($_SERVER['HTTP_IF_NONE_MATCH']) === $etag) ||
    (isset($_SERVER['HTTP_IF_MODIFIED_SINCE']) && trim($_SERVER['HTTP_IF_MODIFIED_SINCE']) === $lastModified)
) {
    http_response_code(304);
    exit;
}

readfile($file);
```

**Проверка в DevTools:**
Подключите `<link rel="stylesheet" href="css.php">` в HTML. Откройте Chrome DevTools → вкладка **Network** (убедитесь, что галочка *Disable cache* снята).
* При переходе по ссылке или повторном открытии в столбце *Size* отобразится `from memory cache` или `from disk cache`.
* При обновлении через F5 браузер отправит `If-None-Match` / `If-Modified-Since` и получит `304 Not Modified`.

---

## Практическая работа 12 — Вариант 1 (Оптимизация SQL)

### Задание 1. Анализ запросов с помощью EXPLAIN
```sql
EXPLAIN SELECT * FROM users WHERE email = 'student@example.com';
```
1. **До индекса:** В столбце `type` будет `ALL` (полное сканирование таблицы), `key` — `NULL`. Индекс не используется.
2. **Добавление индекса и проверка:**
```sql
CREATE INDEX idx_users_email ON users(email);
EXPLAIN SELECT * FROM users WHERE email = 'student@example.com';
```
3. **После индекса:** `type` изменится на `ref` (или `const` при `UNIQUE`), `key` покажет `idx_users_email`, а число проверяемых строк (`rows`) уменьшится до `1`.

### Задание 2. Составные индексы
1. Для запроса `SELECT * FROM orders WHERE user_id = 10 ORDER BY created_at DESC;`:
```sql
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);
```
**Порядок:** сначала `user_id` (точное равенство `=`), затем `created_at` (сортировка `ORDER BY`), что исключает `Using filesort`.

2. Для запроса `SELECT * FROM orders WHERE status = 1 AND created_at > NOW() - INTERVAL 7 DAY;`:
```sql
CREATE INDEX idx_orders_status_created ON orders(status, created_at);
```
**Порядок:** сначала `status` (равенство), затем `created_at` (диапазон `>`). Поля с равенством в составном индексе всегда идут перед полями с диапазонами.

### Задание 3. Переписать медленный запрос
1. **Причина медленной работы:** Вызов функции `DATE(event_time)` для столбца делает условие не-SARGable — СУБД не может использовать B-Tree индекс и вынуждена вычислять функцию для каждой строки таблицы (Full Table Scan).
2. **Оптимизированный запрос:**
```sql
SELECT * FROM logs
WHERE event_time >= '2024-10-01 00:00:00'
  AND event_time <  '2024-10-02 00:00:00';
```
3. **Индекс:**
```sql
CREATE INDEX idx_logs_event_time ON logs(event_time);
```

### Задание 4. Оптимизация структуры таблицы `products`
```sql
CREATE TABLE products (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    price DECIMAL(10, 2) UNSIGNED NOT NULL,
    stock INT UNSIGNED NOT NULL DEFAULT 0,
    category VARCHAR(100) NOT NULL
);
```
* `id BIGINT` → `INT UNSIGNED PRIMARY KEY` (4 байта вместо 8, хватает до ~4.2 млрд записей, добавлен первичный ключ).
* `title TEXT` → `VARCHAR(255)` (быстрее индексируется и хранится в памяти при сортировках).
* `price DOUBLE` → `DECIMAL(10, 2)` (исключает ошибки округления плавающей точки для денежных сумм).
* `stock INT` → `INT UNSIGNED` (количество товара на складе не бывает отрицательным).
* `category VARCHAR(255)` → `VARCHAR(100)` (достаточная длина, либо вынесение в отдельную таблицу категорий).

### Задание 5. Нормализация (3NF)
Проблема исходной таблицы: данные пользователя (`user_email`, `user_city`) зависят от `user_id`, а данные товара (`product_name`, `product_category`) — от `product_id`. Это создаёт дублирование и аномалии обновления.

**Нормализованная структура:**
```sql
CREATE TABLE users (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    city VARCHAR(100) NOT NULL
);

CREATE TABLE products (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id INT UNSIGNED NOT NULL,
    product_id INT UNSIGNED NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```
**Преимущества:** устраняется избыточность хранения, при изменении города пользователя или названия товара обновляется только одна строка в своей таблице, а таблица `orders` становится компактнее.

### Задание 6. Кэширование в Redis (PHP)
```php
<?php
$redis = new Redis();
$redis->connect('127.0.0.1', 6379);

$cacheKey = 'top_10_products_by_rating';
$cached = $redis->get($cacheKey);

if ($cached !== false) {
    $products = json_decode($cached, true);
} else {
    $stmt = $pdo->query("SELECT * FROM products ORDER BY rating DESC LIMIT 10");
    $products = $stmt->fetchAll(PDO::FETCH_ASSOC);
    $redis->setex($cacheKey, 300, json_encode($products)); // TTL 5 минут (300 сек)
}
```

---

## Практическая работа 12 — Вариант 2 (Основы SQL)

```sql
-- Часть 1. Таблица пользователей
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL
);

INSERT INTO users (name, email) VALUES
('Иван', 'example@example.com'), ('Анна', 'anna@mail.ru'), ('Пётр', 'petr@mail.ru'),
('Ольга', 'olga@mail.ru'), ('Дмитрий', 'dima@mail.ru'), ('Елена', 'elena@mail.ru'),
('Сергей', 'serg@mail.ru'), ('Мария', 'maria@mail.ru'), ('Алексей', 'alex@mail.ru'),
('Наталья', 'nat@mail.ru');

SELECT * FROM users;
SELECT * FROM users WHERE email = 'example@example.com'; -- Найдёт 1 запись
SELECT * FROM users WHERE email = 'noone@example.com';   -- Пустой результат

-- Часть 2. Таблица заказов
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    total_price DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

INSERT INTO orders (user_id, total_price) VALUES
(1, 1500.00), (1, 2300.50), (2, 500.00), (3, 4200.00), (3, 120.00),
(4, 990.00), (5, 3100.00), (6, 450.00), (7, 8000.00), (8, 600.00);

SELECT * FROM orders;
SELECT * FROM orders WHERE user_id = 1;

-- Часть 3. JOIN
-- Имя пользователя и его заказы (INNER JOIN)
SELECT u.name, o.id AS order_id, o.total_price
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- Все пользователи и суммы заказов (LEFT JOIN)
SELECT u.name, o.total_price
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;

-- Пользователи без заказов
SELECT u.id, u.name
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.id IS NULL;

-- Часть 4. Подзапросы
-- Подсчёт заказов через подзапрос
SELECT u.id, u.name,
       (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id) AS orders_count
FROM users u;

-- Подсчёт заказов через JOIN + GROUP BY
SELECT u.id, u.name, COUNT(o.id) AS orders_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name;

-- Часть 5. Индексы
CREATE INDEX idx_users_email ON users(email);
EXPLAIN SELECT * FROM users WHERE email = 'example@example.com'; -- type: ref
DROP INDEX idx_users_email ON users;
EXPLAIN SELECT * FROM users WHERE email = 'example@example.com'; -- type: ALL

-- Часть 6. Вставка, обновление и удаление
INSERT INTO users (name, email) VALUES ('Новичок', 'new@example.com');
INSERT INTO orders (user_id, total_price) VALUES (1, 999.00);
UPDATE orders SET total_price = 1999.00 WHERE id = 1;
DELETE FROM orders WHERE id = 2;

SELECT * FROM users;
SELECT * FROM orders;
```

---

## Практическая работа 13 (SPA «To-Do List» и оптимизация DOM)

**`index.html` (базовый функционал + оптимизация через `DocumentFragment`):**
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>To-Do List</title>
</head>
<body>
  <form id="todo-form">
    <input type="text" id="todo-input" placeholder="Новая задача" required>
    <button type="submit">Добавить</button>
  </form>
  <button id="add-many">Добавить 500 задач (тест)</button>
  <ul id="todo-list"></ul>

  <script>
    const form = document.getElementById('todo-form');
    const input = document.getElementById('todo-input');
    const list = document.getElementById('todo-list');
    const addManyBtn = document.getElementById('add-many');

    function createTodoElement(text) {
      const li = document.createElement('li');
      const span = document.createElement('span');
      span.textContent = text;

      const editBtn = document.createElement('button');
      editBtn.textContent = 'Редактировать';
      editBtn.onclick = () => {
        const next = prompt('Новый текст:', span.textContent);
        if (next !== null && next.trim()) span.textContent = next.trim();
      };

      const delBtn = document.createElement('button');
      delBtn.textContent = 'Удалить';
      delBtn.onclick = () => li.remove();

      li.append(span, ' ', editBtn, ' ', delBtn);
      return li;
    }

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      list.appendChild(createTodoElement(input.value.trim()));
      input.value = '';
    });

    // Пакетная вставка через DocumentFragment
    addManyBtn.addEventListener('click', () => {
      const fragment = document.createDocumentFragment();
      for (let i = 1; i <= 500; i++) {
        fragment.appendChild(createTodoElement(`Задача №${i}`));
      }
      list.appendChild(fragment);
    });
  </script>
</body>
</html>
```

**Ответы на вопросы:**
* **Взаимодействие с DOM:** Элементы создаются изолированно в памяти (`createElement`), после чего добавляются в реальный DOM.
* **Проблема циклов с DOM:** Вставка в `<ul>` на каждой итерации цикла провоцирует лишние пересчёты макета (Reflow).
* **Проверка в DevTools:** Во вкладке **Performance** видно сокращение фазы *Layout* при использовании `DocumentFragment`, а в **Memory → Heap Snapshot** (после сборки мусора) удалённые узлы не должны оставаться в виде `Detached HTMLLIElement`.

---

## Практическая работа 14 (Архитектура, Event Loop, Память, Async)

### Часть 1. Разделение на 3 модуля (`type="module"`)
1. `state.js` — хранит массив задач и методы работы с данными (`add`, `remove`, `edit`). Не знает о DOM.
2. `ui.js` — отвечает за рендер и делегирование событий. Не зависит от способа хранения данных.
3. `app.js` — точка входа, связывает `state.js` и `ui.js` при инициализации страницы.

### Часть 2. Event Loop (Добавление 1000 задач)
```javascript
// Вариант A: синхронное добавление (блокирует поток)
function add1000Sync() {
  const fragment = document.createDocumentFragment();
  for (let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Задача ${i}`;
    fragment.appendChild(li);
  }
  list.appendChild(fragment);
}

// Вариант B: разбиение на чанки через macrotask (setTimeout)
function add1000Chunked() {
  let i = 0;
  function nextChunk() {
    const fragment = document.createDocumentFragment();
    const end = Math.min(i + 100, 1000);
    for (; i < end; i++) {
      const li = document.createElement('li');
      li.textContent = `Задача ${i}`;
      fragment.appendChild(li);
    }
    list.appendChild(fragment);
    if (i < 1000) setTimeout(nextChunk, 0);
  }
  setTimeout(nextChunk, 0);
}
```
* **Почему вариант B плавнее:** Между макрозадачами (`setTimeout`) браузер успевает обработать пользовательские события (клики, скролл) и перерисовать кадр.
* **Macrotasks vs Microtasks:** `setTimeout` создаёт *macrotask* (даёт окну время на рендеринг). `Promise.resolve()` создаёт *microtask* — вся очередь микрозадач выполняется до отрисовки следующего кадра, поэтому одни только промисы не спасают от зависания UI.

### Часть 3. Long tasks и их устранение
```javascript
// Long task (блокирует UI)
function heavyFilterSync(items) {
  return items.filter(item => {
    for (let j = 0; j < 10000; j++) Math.sqrt(j);
    return item.active;
  });
}

// Оптимизированный вариант с чанками
async function heavyFilterAsync(items, chunkSize = 100) {
  const result = [];
  for (let i = 0; i < items.length; i += chunkSize) {
    const chunk = items.slice(i, i + chunkSize);
    for (const item of chunk) {
      for (let j = 0; j < 10000; j++) Math.sqrt(j);
      if (item.active) result.push(item);
    }
    await new Promise(r => setTimeout(r, 0));
  }
  return result;
}
```

### Часть 4. Reflow и Repaint
* **Reflow (Layout):** изменение `width`, `height`, `margin`, `padding`, добавление/удаление узлов DOM.
* **Repaint:** изменение `color`, `background`, `box-shadow`, `visibility`.
* **Вывод:** **Reflow** значительно дороже, так как требует пересчёта геометрии и позиций элементов (часто всей страницы), после чего всё равно выполняется Repaint.

### Часть 5. Утечки памяти
Если навешивать отдельные обработчики на каждую задачу и оставлять замыкания или ссылки на DOM-узлы после удаления, в Heap Snapshot появляются `Detached HTMLLIElement`.
**Исправление через делегирование событий:**
```javascript
list.addEventListener('click', (e) => {
  if (e.target.matches('.delete-btn')) {
    e.target.closest('li').remove();
  }
});
```

### Часть 6. Асинхронные операции
```javascript
// Параллельная загрузка
async function loadAll() {
  const [tasks, users] = await Promise.all([
    fetch('/api/tasks').then(r => r.json()),
    fetch('/api/users').then(r => r.json())
  ]);
}

// Отмена предыдущего запроса через AbortController
let controller = null;
async function searchTasks(query) {
  if (controller) controller.abort();
  controller = new AbortController();
  try {
    const res = await fetch(`/api/tasks?q=${encodeURIComponent(query)}`, {
      signal: controller.signal
    });
    return await res.json();
  } catch (err) {
    if (err.name === 'AbortError') console.log('Запрос отменён');
  }
}
```
* **Эффект для производительности и UX:** Отмена устаревших запросов экономит трафик, снижает нагрузку на сеть/сервер и устраняет состояние гонки (race condition), когда старый ответ перезаписывает более свежие данные.

---

## Практическая работа 15 (V8, JIT, Скрытые классы, Потоки, Service Workers)

### Часть 1. JIT: Ignition → TurboFan
```javascript
function add(a, b) {
  return a + b;
}
// Прогрев числами -> TurboFan компилирует машинный код для чисел
for (let i = 0; i < 100000; i++) add(i, i + 1);
// Смена типа -> деоптимизация (bailout) в интерпретатор Ignition
add("hello ", "world");
```
* **Вывод:** Смена типов нарушает предположения (type feedback), сделанные JIT-компилятором TurboFan, вызывая откат (деоптимизацию) и падение скорости.

### Часть 2. Hidden Classes и Inline Caching
```javascript
function getX(obj) { return obj.x; }

const a = { x: 1, y: 2 };
const b = { y: 2, x: 1 }; // Другой порядок свойств -> другой Hidden Class

for (let i = 0; i < 100000; i++) {
  getX(a);
  getX(b);
}
```
* **Вывод:** Объекты с одинаковым набором и **порядком** свойств разделяют один Hidden Class (Shape/Map). Inline Caching (IC) запоминает смещение свойства в памяти, позволяя обращаться к нему за `O(1)`.

### Часть 3. Monomorphic, Polymorphic и Megamorphic код
```javascript
const getProp = o => o.a;
const mono = [{ a: 1 }, { a: 2 }];                                            // 1 форма
const poly = [{ a: 1 }, { a: 1, b: 2 }, { a: 1, c: 3 }];                       // 2-4 формы
const mega = [{ a: 1 }, { a: 1, b: 2 }, { a: 1, c: 3 }, { a: 1, d: 4 }, { a: 1, e: 5 }]; // >4 форм
```
* **Вывод:** **Monomorphic** (1 форма) работает быстрее всех; **Polymorphic** (2–4 формы) проверяет небольшой список классов; **Megamorphic** (>4 форм) отключает локальный IC и переходит к медленному поиску. Предсказуемость обеспечивает создание объектов по единому шаблону (конструктор, класс или одинаковый литерал).

### Часть 4. Оптимальные структуры объектов и массивы
```javascript
// Неоптимально: пошаговое добавление меняет Hidden Class
const u1 = {}; u1.name = 'Alex'; u1.age = 20;
// Оптимально: сразу готовая структура
const u2 = { name: 'Alex', age: 20 };

// Массивы
const mixed = [1, 'str', true, {}]; // PACKED_ELEMENTS (медленнее)
const nums = [1, 2, 3, 4];          // PACKED_SMI_ELEMENTS (быстрее)
const typed = new Int32Array(1000);  // Типизированный массив в непрерывном буфере
```
* **Вывод:** Однородные плотные массивы (и особенно `TypedArray`) позволяют движку работать с сырыми значениями в памяти без боксинга и проверок типов на каждой итерации.

### Часть 5. Микрооптимизации циклов и функций
```javascript
function sum(arr) {
  let s = 0;
  for (let i = 0, len = arr.length; i < len; i++) s += arr[i];
  return s;
}
```
* **Вывод:** Усложнение логики и ветвления в горячих циклах мешают JIT-оптимизациям и предсказанию переходов. Создание новых объектов внутри цикла перегружает сборщик мусора (Minor GC), поэтому полезно переиспользовать объекты. Движок инлайнит короткие мономорфные функции без `try/catch`, `eval` и `arguments`.

### Часть 6. Асинхронность и Backpressure
```javascript
async function runWithLimit(tasks, limit = 3) {
  const executing = new Set();
  const results = [];
  for (const task of tasks) {
    const p = Promise.resolve().then(() => task());
    results.push(p);
    executing.add(p);
    p.finally(() => executing.delete(p));
    if (executing.size >= limit) {
      await Promise.race(executing);
    }
  }
  return Promise.all(results);
}
```
* **Вывод:** Ограничение concurrency (backpressure) защищает от переполнения памяти, исчерпания сокетов и падения сервера под пиковой нагрузкой.

### Часть 7. Streaming и Chunk-based processing
```javascript
async function processInChunks(bigArray, chunkSize = 1000) {
  for (let i = 0; i < bigArray.length; i += chunkSize) {
    const chunk = bigArray.slice(i, i + chunkSize);
    chunk.forEach(item => { /* обработка */ });
    await new Promise(resolve => setTimeout(resolve, 0));
  }
}
```
* **Вывод:** Обработка чанками не блокирует Event Loop и экономит оперативную память. Маленькие чанки увеличивают накладные расходы на планирование, слишком большие — вызывают лаги интерфейса.

### Часть 8. Service Workers и кэширование (`sw.js`)
```javascript
const CACHE_NAME = 'static-v1';
const ASSETS = ['/', '/index.html', '/style.css', '/app.js'];

self.addEventListener('install', (e) => {
  e.waitUntil(caches.open(CACHE_NAME).then(c => c.addAll(ASSETS)));
});

self.addEventListener('fetch', (e) => {
  // Stale-While-Revalidate
  e.respondWith(
    caches.match(e.request).then(cached => {
      const fetchPromise = fetch(e.request).then(networkRes => {
        caches.open(CACHE_NAME).then(c => c.put(e.request, networkRes.clone()));
        return networkRes;
      });
      return cached || fetchPromise;
    })
  );
});
```
> * **Cache First:** `return cached || fetch(e.request)` — подходит для неизменяемой статики (JS, CSS, шрифты, изображения).
> * **Network First:** `fetch(e.request).catch(() => caches.match(e.request))` — подходит для актуальных данных (API, профиль, новости).
> * **Prefetch** предварительно загружает ресурсы для будущих переходов, а **Background Sync** откладывает отправку запросов до восстановления интернет-соединения.
