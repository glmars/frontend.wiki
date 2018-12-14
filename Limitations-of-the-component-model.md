# Introduction
In our company we have started using Binding.scala in several projects. The library is wonderful, especially when you write code like web designer does. But when we started decomposing our code, we faced the limitations of the component model, especially when processing child elements.

This issue is a meta-task to discuss this limitations

# There are two component models in Binding.scala
Let's extract internal `div` in this example as a component:
```html
<div><div class="dialog"/></div>
```
Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/36bd68aa41803ccd8695158a0f0d02994d915ec0)

## @dom functions (official)
Official way is using a regular function with `@dom` annotation:
```scala
@dom
def dialog: Binding[Div] = <div class="dialog"/>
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

# Features of the component model
## Using attributes of an underline html element
It easily possible using attributes of an underline html element.

1) We should slightly change the implementation of our **@dom component**
    ```scala
    @dom
    def dialog(id: String): Binding[Div] = <div id={id} class="dialog"/>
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

Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/954a379d900ed9247756f19431e6ab39ec165e36)

## Creating a component attribute
In this chapter we'll create a `caption` attribute for our dialog.
And second goal is check possibility of using bindable attributes.

1) It's only an additional parameter of **@dom component** function:
    ```scala
    @dom
    def dialog(id: String, caption: Binding[String]): Binding[Div] = <div id={id} class="dialog" data:dialog-caption={caption.bind}/>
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

Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/3b84538624aa686c8103adfd77591c5669cac8e5)

## Containment
> Some components don’t know their children ahead of time. This is especially common for components like Sidebar or Dialog that represent generic “boxes”.
([source](https://reactjs.org/docs/composition-vs-inheritance.html#containment))

Children can be empty, can consist from a single or several nodes, can contain option node, text node etc. and their combinations. 

1) A common type for all of this is `BindingSeq[Node]`, you can easily add such parameter to **@dom component** function:
    ```scala
    @dom
    def dialog(children: BindingSeq[Node]): Binding[Div] = <div class="dialog">{children}</div>
    ```
    but using of this is not so simple:
    ```scala
    val warning = Some(<div>warning</div>)
    <div>{dialog(Constants(<div>Some text</div> +: warning.bind.toSeq:_*)).bind}</div>
    ```
    converting types to `BindingSeq[Node]` makes code less readable and _kills a partial update_:exclamation:

2) Nothing changed in the implementation of **user defined tag**. And any kind of children can be used like a charm :smile::
    ```scala
    val warning = Some(<div>warning</div>)
    <div><dialog><div>Some text</div>{warning.bind}</dialog></div>
    ```

Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/53b68eecc98196a12230b96d0b53c6bb52a2ddc8)

## Multiple “holes” in a component
> While this is less common, sometimes you might need multiple “holes” in a component
([the same source](https://reactjs.org/docs/composition-vs-inheritance.html#containment))

In both component models you can add `BindingSeq[Node]` parameter and have hard way on using it :disappointed:

## Painless HTML creation

1) As you can see in previous examples, HTML creation is easy in **@dom component** (because of `@dom` magic):
    ```scala
    @dom
    def dialog(id: String, caption: Binding[String]): Binding[Div] = <div id={id} class="dialog" data:dialog-caption={caption.bind}/>
    ```

2) Unfortunately, it isn't possible to use `@dom` for implementing **user defined tag**. It would be great if we could write something like this:
    ```scala
    object Dialog {
      @dom
      def apply(id: String, caption: Binding[String]): Binding[Div] = <div id={id} class="dialog" data:dialog-caption={caption.bind}/>
    }

    implicit final class UserTags(x: TagsAndTags2.type) {
      val dialog = Dialog
    }
    ```
    when using stays the same as before:
    ```scala
    <div><dialog id="message" caption={caption.bind}/></div>
    ```
Please, see full source code [here](https://github.com/glmars/Binding.scala/commit/29f23228ab51dc2f229a52fb14562a15fc7bf5f9)

Ops, there is some ugly [workaround](https://github.com/ThoughtWorksInc/Binding.scala/issues/4#issuecomment-273739769) 

# Conclusion

## Current state

|                        |        @dom        |         tag        |
|------------------------|:------------------:|:------------------:|
| html element attribute | :heavy_check_mark: | :heavy_check_mark: |
| component attribute    | :heavy_check_mark: | :heavy_check_mark: |
| bindable attribute     | :heavy_check_mark: | :heavy_check_mark: |
| containment            |     :no_entry:     | :heavy_check_mark: |
| multiple “holes”       |     :no_entry:     |     :no_entry:     |
| painless HTML creation | :heavy_check_mark: |     :no_entry:     |


## Possible improvements

1. Painless conversion of any types of children to `BindingSeq[Node]` (or to any other more appropriate type)
1. In my opinion, user defined tags is powerful and elegant concept and it should get an official support :wink:
1. ...

# List of references
1. https://github.com/ThoughtWorksInc/Binding.scala/pull/110
1. https://github.com/ThoughtWorksInc/Binding.scala/issues/43
1. https://scalafiddle.io/sf/gII6UlB/0
1. https://github.com/ThoughtWorksInc/Binding.scala/issues/42
1. https://github.com/ThoughtWorksInc/Binding.scala/issues/4
1. https://reactjs.org/docs/composition-vs-inheritance.html#containment