## ViewController

ViewController - класс обеспечивающий взаимодействие View и Store, также хранит ссылку на Store

Для того чтобы выполнить какую-нибудь логику обработки пользовательского интерфейса необходимо сформировать Action и оправить его в Store. Так как ViewController имеет доступ к Store, то необходимо делать это через него.

Для создания события используется метод ``dispatchAction(action)``. Так же мы должны иметь возможность обновить UI, после того как отработает логика. Для этого необходимо подписаться на State во ViewController, и отправить State во View, а он уже обновит UI в соответствии с состоянием.


![store](https://github.com/FabitMobile/UDF/assets/16208914/23f85dc1-7efe-456c-ac04-903793b85d27)

## Android View

ViewController реализует логику подписки на Store, и обновление View, вызывая ``renderState(state)``. Для того чтобы можно было использовать данный механизм, необходимо чтобы наша View реализовала интерфейс StateView:

```
interface StateView<State> {
    fun renderState(state: State)
}
```

Помимо этого ViewController является ``LifecycleEventObserver`` для View, другими словами он знает про жизненый цикл View. Что нам это дает? Самое главное - это подписка на Store при создании и возобновлении View (create/resume). Когда наступает событие onPause у View, ViewController отписывается от Store. Таким образом, у нас не произойдет ошибки, если не ожидается, что View должна обновляться из-за смены состояния. При возобновлении (onResume), ViewController заново подпишется на Store и обновит View в соответствии с последним состоянием, которое может измениться в то время пока View находится в onPause. Если View разрушится (onDestroy), то ViewController отпишется от Store, и пошлет ему команду закрыть все подписки на Action и их обработку, таким образом Store больше не будет обрабатывать логику и не сменит состояние.

Для обработки жизненного цикла ViewController необходимо зарегистрировать

```
private val viewController by viewControllers<ExampleViewController>()

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    registerViewController(viewController)
}
```

## Jetpack Compose

Отличается отсутствием регистрации и интерфейса `StateView`, `@Composable fun renderState` вызывается сразу в compose контексте и возвращает ComposeState<State>. Наличие контекста позволяет обработать состояния жизненного цикла `@Composable` элемента

## Events

Поддерживаются в EventsViewController соответствующих модулей