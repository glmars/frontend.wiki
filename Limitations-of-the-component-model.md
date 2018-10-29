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
It is a regular function with `@dom` annotation:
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
2-...) реализация различных аспектов в той и той 

## Attributes
Both component models support this. Please, see using of `id` attribute above.

## Bindable attributes

простота создания @dom html

containment simple

containment rich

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