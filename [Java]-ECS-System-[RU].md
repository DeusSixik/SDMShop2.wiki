Мы перешли на архитектуру [ECS](https://en.wikipedia.org/wiki/Entity_component_system), что позволяет создавать максимально гибкие и расширяемые решения для магазина. Вместо жесткого наследования (OOP) мы используем композицию.

## Особенности
- **Разделение ответственности (SRP)**: Каждый компонент решает только одну узкую задачу (например, проверка цены или выдача предмета). Это позволяет писать чистый код и тестировать компоненты независимо от всего магазина.
- **Гибкость композиции**: Вы можете добавлять несколько одинаковых или разных компонентов на одну сущность (`ShopEntity`). Например, настроить покупку товара за 2 разных вида валюты (два `CostComponent`), при которой выдаются 3 разных предмета (три `RewardComponent`) только в определенное время суток (`ConditionComponent`).
- **Масштабируемость и Аддоны**: Новые механики внедряются путем создания новых компонентов без изменения ядра магазина (Open-Closed Principle). Сторонние разработчики могут легко регистрировать свои кастомные компоненты (например, оплату маной из другого мода), и магазин автоматически начнет с ними работать.
- **Оптимизация сети (Smart Sync)**: Благодаря компонентному подходу мы полностью контролируем трафик. Свойство `shouldSync()` позволяет отправлять клиенту только визуальные данные, оставляя тяжелую или секретную логику (например, выполнение серверных команд) исключительно на сервере.
- **Декларативная сериализация**: Сохранение данных магазина в JSON стало плоским и человекочитаемым. `ShopEntity` - это просто список независимых блоков данных, которые легко редактировать вручную без запуска игры.

## API
### ShopEntity
Управляет жизненным циклом и хранением компонентов. Выступает в роли "Контейнера" в архитектуре ECS.


Method | Params | Return | Description
-- | -- | -- | --
addComponent(T component) | T (ShopComponent) | T | Добавляет компонент, устанавливает ему root и сортирует коллекцию по priority().
hasComponent(Class<?> type) | Class<?> | boolean | Проверяет наличие компонента указанного класса (О(N) обход).
getComponent(Class<T> type) | Class<T> | Optional<T> | Возвращает первый найденный компонент по классу.
getComponents() | - | List<ShopComponent> | Возвращает unmodifiableList всех компонентов. (Zero-allocation)
getComponents(Class<T> type) | Class<T> | List<T> | Возвращает список всех компонентов заданного типа. Аллоцирует новый список!
serializeNetwork(...) | FriendlyByteBuf buf | void | Пишет в буфер только те компоненты, у которых shouldSync() == true.
deserializeNetwork(...) | FriendlyByteBuf buf | void | Очищает список, читает данные с сервера и вызывает initializeClientOnlyComponents().

### ShopComponent
Базовый абстрактный класс для любой логики (Условия, Стоимость, Награды, Визуал).


Method | Params | Return | Description
-- | -- | -- | --
init() | - | void | Жизненный цикл. Вызывается после того, как все компоненты десериализованы/добавлены.
priority() | - | int | Определяет порядок компонента в ShopEntity (чем меньше, тем ближе к началу списка).
shouldSync() | - | boolean | Если false, компонент существует только там, где был создан (исключается из сетевых пакетов).
getType() | - | IComponentType<?> | Возвращает тип для (де)сериализации. Обязан быть реализован наследниками.
getRoot() | - | ShopEntity | Возвращает сущность, к которой привязан компонент. Устанавливается 1 раз.

### IComponentType
Интерфейс-фабрика. Отвечает за маппинг данных компонента в JSON и ByteBuf.

Method | Params | Return | Description
-- | -- | -- | --
getId() | - | ResourceLocation | Уникальный идентификатор компонента для реестра.
serialize(...) | T component | JsonObject | Конвертирует состояние компонента в JSON (для сохранения файла магазина).
deserialize(...) | JsonObject json | T | Создает новый инстанс компонента из JSON-данных.
toNetwork(...) | ByteBuf, T | void | Пишет данные компонента в сетевой пакет.
fromNetwork(...) | FriendlyByteBuf | T | Читает данные из сетевого пакета и создает инстанс.

## Регистрация компонентов
Выполняется один раз на этапе инициализации мода
```java
// ShopComponentRegistry.register(IComponentType<?> type)
ShopComponentRegistry.register(MoneyCostComponent.TYPE);
```

## Пример

```java
ShopEntry entry = ...

MoneyCostComponent moneyComponent = entry.addComponent(new MoneyCostComponent(
        ResourceLocation.tryBuild("sdm", "money_1"), 10
));

MoneyCostComponent moneyComponent2 = entry.addComponent(new MoneyCostComponent(
        ResourceLocation.tryBuild("sdm", "money_2"), 0.5d
));

/*
    Для инициализации компонентов нужно вызвать данный метод.
    Вы обязательно должны вызывать данны метод на сервере !

    Без него базовые помпоненты не будет добавлены !
    Без него метод init у компонентов не будет вызван !
 */
entry.initializeServerOnlyComponents();

if(moneyComponent.canPay(player) && moneyComponent2.canPay(player)) {
    // ...
}

/*
    Для удобства мы оборачиваем компонент в Optional
 */
Optional<CategoryComponent> categoryOpt = entry.getComponent(CategoryComponent.class);

/*
    Вы так же можете проверить существует ли этот компонент.
 */
boolean value = entry.hasComponent(CategoryComponent.class);
```