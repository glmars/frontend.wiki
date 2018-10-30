# Introduction
0) сказать, что мы начали использовать эту библиотеку при разработке нескольких реальных проектов и она замечательная если ты пишешь интерфейс, как верстальщик, но если начать разбивать код на элементы, проявляются ограничения компонентной модели, в особенности при работе с детьми
1) сказать что это мета задача - обсуждение

# There are two component models in Binding.scala
Let's extract internal `div` in this example as a component:
```html
<div><div class="dialog"/></div>
```
Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/f17decf8da6ea84da2a08bcebf8652a07ee508c7)

## @dom functions (official)
Official way is using a regular function with `@dom` annotation:
```scala
@dom
def dialog = <div class="dialog"/>
```
Which can be used in other `@dom` functions:
```scala
<div>{dialog.bind}</div>
```

## User defined tags (unofficial)
This is undocumented, but it is possible to write composable user defined tags. The same component as above is:
```scala
implicit final class UserTags(x: TagsAndTags2.type) {
  object dialog {
    def render: Div = {
        val div = x.div.render
        div.className = "dialog"
        div
    }
  }
}
```
Which can be used in `@dom` functions:
```scala
<div><dialog/></div>
```

In my opinion, user defined tags is powerful and elegant concept and it should get an official support :wink: 

# Features of the component model
## Using attributes of an underline html element
It easily possible using attributes of an underline html element.

1) We should slightly change the implementation of our **@dom component**
    ```scala
    @dom
    def dialog(id: String) = <div id={id} class="dialog"/>
    ```
    and using:
    ```scala
    <div>{dialog("message").bind}</div>
    ```

2) Nothing changed in the implementation of **user defined tag**.  
Use it like this:
    ```scala
    <div><dialog id="message"/></div>
    ```

Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/34a2fb1c466c3f49231a19f2e89fb623e89daa70)

## Creating a component attribute
In this chapter we'll create a `caption` attribute for our dialog.
And second goal is check possibility of using bindable attributes.

1) It's only an additional parameter of **@dom component** function:
    ```scala
    @dom
    def dialog(id: String, caption: Binding[String]) = <div id={id} class="dialog" data:dialog-caption={caption.bind}/>
    ```
    and using:
    ```scala
    val caption = Var("Caption")
    <div>{dialog("message", caption).bind}</div>
    ```

2) Implementing the same for **user defined tag** is hard. But using is easy and simple.
    ```scala
    <div><dialog id="message" caption={caption.bind}/></div>
    ```

Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/1317c2c2ac648ba4b8f2de82266ec40397010539)

## Containment
> Some components don’t know their children ahead of time. This is especially common for components like Sidebar or Dialog that represent generic “boxes”.
([source](https://reactjs.org/docs/composition-vs-inheritance.html#containment))

:exclamation::exclamation::exclamation: draft :exclamation::exclamation::exclamation:

## Multiple “holes” in a component
> While this is less common, sometimes you might need multiple “holes” in a component
([the same source](https://reactjs.org/docs/composition-vs-inheritance.html#containment))

:exclamation::exclamation::exclamation: draft :exclamation::exclamation::exclamation:

## Painless HTML creation

1) As you can see in previous examples, HTML creation is easy in **@dom component** (because of `@dom` magic):
    ```scala
    @dom
    def dialog(id: String, caption: Binding[String]) = <div id={id} class="dialog" data:dialog-caption={caption.bind}/>
    ```

2) Unfortunately, it isn't possible to use `@dom` for implementing **user defined tag**. It would be great if we could write something like this:
    ```scala
    object Dialog {
      @dom
      def apply(id: String, caption: Binding[String]) = <div id={id} class="dialog" data:dialog-caption={caption.bind}/>
    }
    ```
    and using this something like:
    ```scala
    <div><Dialog id="message" caption={caption.bind}/></div>
    ```
Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/8b98d80a0d36075af4ac2c1608b42c2a9f9c131a)

## etc.

:exclamation::exclamation::exclamation: draft :exclamation::exclamation::exclamation:

2-...) реализация различных аспектов в той и той 

Поддержка всех типов и их комбинаций в детях

Компонент из нескольких нод (например, вложенных, или рядом) и дети вставляются не в последнюю

Если есть две пачки детей вставляемых в разные места

С кастом тегами можно одних детей, но сложности с составлением html без @dom

# Conclusion
Табличка с результатами, кто, что умеет, кто что не умеет

# List of references
1. https://github.com/ThoughtWorksInc/Binding.scala/pull/110
1. https://github.com/ThoughtWorksInc/Binding.scala/issues/43
1. https://scalafiddle.io/sf/gII6UlB/0
1. https://github.com/ThoughtWorksInc/Binding.scala/issues/42
1. https://github.com/ThoughtWorksInc/Binding.scala/issues/4
1. https://reactjs.org/docs/composition-vs-inheritance.html#containment