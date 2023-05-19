

<!-- [[[
  DefinitionList(
    {
      "coffee": "A hot drink.",
      "milk": "A cold drink.",
      "water": "A drive that is either hot or cold.",
      "another": "Another drink."
    }
  )
]]] -->
<p>
  <div><i><a id="coffee">coffee</a></i></div>
  <div>&nbsp;&nbsp;A hot drink.</div>
</p>
<p>
  <div><i><a id="milk">milk</a></i></div>
  <div>&nbsp;&nbsp;A cold drink.</div>
</p>
<p>
  <div><i><a id="water">water</a></i></div>
  <div>&nbsp;&nbsp;A drive that is either hot or cold.</div>
</p>
<p>
  <div><i><a id="another">another</a></i></div>
  <div>&nbsp;&nbsp;<a href="#another" data-definition-list-link=1>Another</a> drink.</div>
</p>
<!-- [[[end]]] -->

It would be nice if the word "<a href="#coffee" data-definition-list-link=1>coffee</a>" was decorated with a link back to its definition.




Welcome to the v4-Common_MarkdownModifier wiki!

---

<!-- [[[TableOfContents()]]] -->
<div>1 <a href="#one">One</a></div>
<div>2 <a href="#two">Two</a></div>
<div>&nbsp;&nbsp;2.1 <a href="#three">Three</a></div>
<div>&nbsp;&nbsp;&nbsp;&nbsp;2.1.1 <a href="#four">Four</a></div>
<div>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.1.1 <a href="#five">Five</a></div>
<div>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.1.1.1 <a href="#six">Six</a></div>
<div>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.1.1.2 <a href="#seven">Seven</a></div>
<div>&nbsp;&nbsp;&nbsp;&nbsp;2.1.2 <a href="#eight">Eight</a></div>
<!-- [[[end]]] -->

---

<!-- [[[
  DefinitionList(
    {
      "foo": "A Foo.",
      "bar": "A Bar.",
    },
  )
]]] -->
<p>
  <div><i><a id="foo">foo</a></i></div>
  <div>&nbsp;&nbsp;A <a href="#foo" data-definition-list-link=1>Foo</a>.</div>
</p>
<p>
  <div><i><a id="bar">bar</a></i></div>
  <div>&nbsp;&nbsp;A <a href="#bar" data-definition-list-link=1>Bar</a>.</div>
</p>
<!-- [[[end]]] -->


# One
# Two
## Three
### Four
#### Five
##### Six
##### Seven
### Eight

---
- This is a <a href="#foo" data-definition-list-link=1>foo</a>.
- This is a collection of <a href="#foo" data-definition-list-link=1>foos</a>.
- This is a <a href="#bar" data-definition-list-link=1>bar</a>.
- This is a collection of <a href="#bar" data-definition-list-link=1>bars</a>.
