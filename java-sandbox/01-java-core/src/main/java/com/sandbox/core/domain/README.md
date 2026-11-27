# Моделирование домена: `record`, `enum`, `sealed`, `Optional`

Код этого пакета пишете вы по заданиям Дня 7 (`Money`, `OrderStatus`, `Order`, парсер команд). Здесь теория, сравнение с C#
и источники. Все примеры проверены запуском на JDK 25.

День 7 это практикум недели: вы собираете всё изученное в одну небольшую модель. Главный принцип: **делайте
недопустимые состояния непредставимыми**. Если «заказ с отрицательной суммой» нельзя создать вообще, его не нужно
проверять в десяти местах.

## `enum`: это класс

В Java `enum` это полноценный класс с фиксированным набором экземпляров. У него могут быть поля, конструктор, методы и
даже реализации интерфейсов:

```java
enum OrderStatus {
    NEW("Новый"),
    PAID("Оплачен"),
    SHIPPED("Отправлен"),
    CANCELLED("Отменён");

    private final String title;                       // поле
    OrderStatus(String title) { this.title = title; } // конструктор: неявно private
    String title() { return title; }
}
```

Полезное:

- `OrderStatus.values()` возвращает массив всех констант, `valueOf("PAID")` находит по имени. Неизвестное имя даёт
  `IllegalArgumentException: No enum constant ...` (аналога `TryParse` нет, делайте свой метод, возвращающий `Optional`).
- `name()` (имя константы), `ordinal()` (порядковый номер), `compareTo` сравнивает по порядку объявления
  (`NEW.compareTo(SHIPPED) == -2`). **Не храните `ordinal()` в БД и не опирайтесь на него:** перестановка констант
  изменит номера.
- Константы единственные в своём роде, поэтому их можно сравнивать через `==`.
- `EnumMap` и `EnumSet` быстрее обычных `HashMap`/`HashSet` для ключей-`enum` и хранят порядок объявления
  (`{NEW=2, SHIPPED=1}`).

### Поведение в самих константах

Правила переходов между статусами удобно держать в `enum`:

```java
enum OrderStatus {
    NEW      { boolean canGo(OrderStatus t) { return t == PAID || t == CANCELLED; } },
    PAID     { boolean canGo(OrderStatus t) { return t == SHIPPED || t == CANCELLED; } },
    SHIPPED  { boolean canGo(OrderStatus t) { return false; } },
    CANCELLED{ boolean canGo(OrderStatus t) { return false; } };

    abstract boolean canGo(OrderStatus target);       // каждая константа обязана реализовать
}
```

### `switch` по `enum` и исчерпывающая проверка

```java
static int f(Status s) {
    return switch (s) { case A -> 1; case B -> 2; };    // в enum есть ещё C
}
// ошибка компиляции: the switch expression does not cover all possible input values
```

`switch`-**выражение** (с `->`, возвращающее значение) обязано покрыть все константы. Если добавить новую константу,
каждый такой `switch` без `default` перестанет компилироваться и покажет, где её обработать. Не добавляйте `default`,
иначе эта защита пропадает.

### Сравнение с C#

| C# | Java |
|---|---|
| `enum` это целое число с именем | `enum` это класс с экземплярами |
| `(Status)99` допустим, значения вне списка существуют | невозможно создать значение вне набора |
| нет полей и методов в самом `enum` | поля, конструктор, методы, абстрактные методы |
| `Enum.TryParse` | нет, `valueOf` бросает исключение |
| `[Flags]` для наборов | `EnumSet` |

## Деньги: `BigDecimal` и `record` с инвариантами

Деньги нельзя хранить в `double` (`0.1 + 0.2 != 0.3`, День 1 и 3). Берут `BigDecimal` (аналог `decimal` из C#, но это
класс) и валюту.

Ловушка: у `BigDecimal` равенство учитывает **масштаб** (`scale`):

```java
record RawMoney(BigDecimal amount) {}
new RawMoney(new BigDecimal("2.0")).equals(new RawMoney(new BigDecimal("2.00")))   // false!
```

Поэтому значение **нормализуют в компактном конструкторе** (раздел про `record` из пакета `records`):

```java
record Money(BigDecimal amount, String currency) {
    Money {
        Objects.requireNonNull(amount);
        if (amount.signum() < 0) throw new IllegalArgumentException("сумма не может быть отрицательной");
        amount = amount.setScale(2, RoundingMode.HALF_EVEN);       // всегда 2 знака
    }

    Money plus(Money other) {
        if (!currency.equals(other.currency)) throw new IllegalArgumentException("разные валюты");
        return new Money(amount.add(other.amount), currency);       // новый объект, не изменяем старый
    }
}
// Money(2.0) и Money(2.00) теперь равны (проверено)
```

Правила:

- создавайте `BigDecimal` из **строки** (`new BigDecimal("0.1")`), а не из `double`;
- округление всегда задавайте явно (`RoundingMode`), `HALF_EVEN` («банковское») по умолчанию в финансах;
- операции возвращают **новый** `Money`: объект неизменяем;
- для валюты можно взять `java.util.Currency` (коды ISO 4217) вместо строки.

## `Order`: неизменяемость и защитные копии

```java
record OrderLine(String sku, int quantity, Money price) {
    OrderLine {
        if (quantity <= 0) throw new IllegalArgumentException("количество должно быть положительным");
    }
}

record Order(List<OrderLine> lines, OrderStatus status) {
    Order {
        lines = List.copyOf(lines);        // защитная копия: неизменяемый список
    }
}
```

`List.copyOf` важен: без него вызывающий код мог бы изменить `lines` **после** создания заказа, и инвариант `record`
нарушился бы. Проверено: после `src.clear()` у заказа остаётся 1 строка, а `order.lines().add(...)` бросает
`UnsupportedOperationException`. Изменения выражаются методами, которые **возвращают новый объект**
(`order.withStatus(PAID)`), и перед сменой статуса проверяется `status.canGo(newStatus)`.

## Команды: `sealed` + `record` + `switch`

Набор допустимых команд это закрытая иерархия:

```java
sealed interface Command permits Add, Remove, Quit {}
record Add(String sku, int quantity) implements Command {}
record Remove(String sku) implements Command {}
record Quit() implements Command {}
```

Парсер строки в команду возвращает `Optional<Command>`: пустой, если строка не распознана.

```java
static Optional<Command> parse(String line) {
    String[] p = line.trim().split("\\s+");
    return switch (p[0].toLowerCase(Locale.ROOT)) {            // Locale.ROOT: День 2
        case "add"    -> p.length == 3 ? Optional.of(new Add(p[1], Integer.parseInt(p[2]))) : Optional.empty();
        case "remove" -> p.length == 2 ? Optional.of(new Remove(p[1])) : Optional.empty();
        case "quit"   -> Optional.of(new Quit());
        default       -> Optional.empty();
    };
}
```

Обработка команд через шаблоны, без `default` (вся иерархия покрыта):

```java
static String run(Command c) {
    return switch (c) {
        case Add(String sku, int qty) when qty <= 0 -> "некорректное количество";
        case Add(String sku, int qty)               -> "добавлено " + sku + " x" + qty;
        case Remove(String sku)                     -> "удалено " + sku;
        case Quit q                                 -> "выход";
    };
}
```

Две ловушки (обе проверены):

- в `parse` команда `add apple x` бросит **`NumberFormatException`** из `Integer.parseInt`: ее нужно поймать внутри и
  вернуть `Optional.empty()` (или `Result` с причиной);
- ветка с `when` должна идти **раньше** общей ветки `Add`, иначе ошибка компиляции «dominated by a preceding case label».

## `Optional`: когда уместен

`Optional<T>` это контейнер «значение есть или нет». Он нужен как **возвращаемый тип** метода, когда отсутствие результата
это нормальная ситуация (`Optional<Command> parse(...)`, `Optional<Order> findById(...)`).

Когда **не** использовать: как поле класса, как параметр метода, внутри коллекций (вместо этого пустая коллекция), для
`null`-проверки внутри метода, который сам управляет значением.

Методы и ловушки:

| Метод | Назначение |
|---|---|
| `Optional.of(x)` | обёртка; **`null` бросает `NullPointerException`** (проверено) |
| `Optional.ofNullable(x)` | обёртка, `null` превращает в пустой `Optional` |
| `map`, `flatMap`, `filter` | преобразования без проверок на `null` |
| `ifPresent`, `ifPresentOrElse` | действие, если значение есть (и иначе) |
| `orElse(x)` | значение по умолчанию. **Аргумент вычисляется всегда**, даже если значение есть |
| `orElseGet(() -> x)` | то же, но вычисляется **лениво**, только если значения нет |
| `orElseThrow(...)` | своё исключение, если пусто |
| `get()` | **не используйте без проверки**: на пустом бросает `NoSuchElementException: No value present` |

Проверка `orElse` против `orElseGet` (счётчик вызовов): `present.orElse(compute())` вызвал `compute()` один раз, хотя
значение было; `present.orElseGet(...)` не вызвал. Если значение дорого считать, берите `orElseGet`.

### Что выбрать: `Optional`, `Result` или исключение

| Ситуация | Что использовать |
|---|---|
| значения может не быть, причина неважна | `Optional<T>` |
| ожидаемая ошибка, причина нужна вызывающему (вы писали `Result<T>` в Дне 6) | `Result<T>` (`Ok`/`Err`) |
| нарушен инвариант, ошибка программиста | исключение (`IllegalArgumentException`) |

Сравнение с C#: `Optional<T>` ближе всего к `T?` для ссылочных типов (nullable reference types) и к `Nullable<T>`, но в
Java это обычный объект-обёртка, а не фича языка.

## Тесты

- парсер: `@ParameterizedTest` с `@CsvSource` (`"add apple 3"`, `"remove x"`, `"quit"`, `"zzz"`, `"add apple x"`);
- инварианты: `assertThrows(IllegalArgumentException.class, () -> new Money(new BigDecimal("-1"), "RUB"))`;
- равенство `Money`: `assertEquals(new Money("2.0"), new Money("2.00"))`;
- `enum`: `@EnumSource(OrderStatus.class)` для проверки правил переходов;
- защитная копия: изменить исходный список и проверить, что заказ не изменился.

## Источники

- [Enum Types, Java Tutorials](https://docs.oracle.com/javase/tutorial/java/javaOO/enum.html) (10 мин)
- [Enums, dev.java](https://dev.java/learn/classes-objects/enums/) (10 мин)
- [JEP 361: Switch Expressions](https://openjdk.org/jeps/361) (10 мин)
- [`Optional`, Java 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html) (10 мин, читать API Note: «предназначен для возвращаемых значений»)
- [`BigDecimal`, Java 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html) (10 мин, про `equals`, `scale`, `RoundingMode`)
- [`EnumMap`, Java 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumMap.html) (справочно)
- [`Currency`, Java 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Currency.html) (справочно)
- Повторите: [Records, dev.java](https://dev.java/learn/records/), [JEP 409: Sealed Classes](https://openjdk.org/jeps/409), [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441)
- [Enumeration types, C# (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum) (7 мин, для сравнения)
