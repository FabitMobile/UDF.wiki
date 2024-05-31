Поток данных в Store:

Внешне: ![store-1](https://github.com/FabitMobile/UDF/assets/16208914/6023295d-081d-46ce-9e61-73bb50da651a)
Внутренне: ![store-1 2](https://github.com/FabitMobile/UDF/assets/16208914/3227aa45-ffa6-41b7-9b43-fc387ba2bf6a)

***

Store хранит состояние, также он может хранить списки SideEffect, ActionSource, BindActionSource и ActionHandler.

Компоненты:

* Action - событие возникшее в системе
* State - единое состояние
* Event - опциональное единичное действие не затрагивающее остальные компоненты
* ActionSource - реактивный источник событий для Store
* BindActionSource - реактивный источник событий для Store, который наблюдает за событиями
* SideEffect - побочное действие, возникшее, из-за изменения состояния или события, так же является источником новых событий
* ActionHandler - наблюдатель событий, выполняет действия, но ничего не возвращает
* Reducer - функция, которая принимает Action и State, и возвращает новый State.

Подробнее про Reducer

![store-1 1](https://github.com/FabitMobile/UDF/assets/16208914/bd89f0a0-d532-45cf-89a4-73482a15fd24)

Класс, реализующий _чистую функцию_ reduce, отвечает за логику смены состояний и всех возможных переходов. Основываясь на полученном Action и прошлом State создает новый State и возможные Events

![store-2](https://github.com/FabitMobile/UDF/assets/16208914/9cfb9f44-de39-4385-a5b0-aab8c552e185)
