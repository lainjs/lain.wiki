# JS Binding #define Usage And List

Lain JS Engine : [duktape](http://duktape.org/api.html)

JS binding types : create, binding, get, push, eval

* Create type

***

**#define JS_CREATE_OBJECT**

**Result**   "..." -> "[new object]"

**Codes**

duk_push_object(ctx);<br>
***


* Binding type

***

**#define JS_BINDING_OBJECT_ON_STASH**

**Result**  "[stash object][object][name]" -> "..."

**Codes**

duk_push_global_stash(ctx);<br>
duk_push_object(ctx);<br>
duk_put_prop_string(ctx, -2, obj);<br>
duk_pop(ctx);<br>
***


***

**#define JS_BINDING_THIS_ON_STASH**

**Result**  "[stash object][this][name]" -> "...

**Codes**

duk_push_global_stash(ctx);<br>
JS_GET_THIS<br>
duk_put_prop_string(ctx, -2, obj);<br>
duk_pop(ctx);<br>
***