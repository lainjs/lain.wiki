* Binding type

***

**#define JS_BINDING_OBJECT_ON_STASH(obj)**

**Result**  "[stash object][object][name]" -> "..."

**Codes**

duk_push_global_stash(ctx);<br>
duk_push_object(ctx);<br>
duk_put_prop_string(ctx, -2, obj);<br>
duk_pop(ctx);<br>
***


**#define JS_BINDING_THIS_ON_STASH(obj)**

**Result**  "[stash object][this][name]" -> "..."

**Codes**

duk_push_global_stash(ctx);<br>
JS_GET_THIS<br>
duk_put_prop_string(ctx, -2, obj);<br>
duk_pop(ctx);<br>
***


**#define JS_BINDING_FUNC_ON_STASH(func, name)**

**Result**  "[stash object][func][name]" -> "..."

**Codes**

duk_push_global_stash(ctx);<br>
duk_push_c_function(ctx, func, DUK_VARARGS);<br>
duk_put_prop_string(ctx, -2, name);<br>
duk_pop(ctx);
***

**#define JS_BINDING_FUNC_WITH_STASH_AND_OBJECT(obj, func, name)**

**Result**  "[stash object][object][func][name]" -> "..."

**Codes**

duk_push_global_stash(ctx); <br>
duk_get_prop_string(ctx, -1, obj); <br>
duk_push_c_function(ctx, func, DUK_VARARGS); <br>
duk_put_prop_string(ctx, -2, name); <br>
duk_pop_2(ctx);
***

**#define JS_BINDING_OBJECT_ON_THIS(idx, name)**

**Result**  "[object]...[this][copy object][name]" -> "[object]..."

**Codes**

JS_GET_THIS<br>
duk_dup(ctx, idx);<br>
duk_put_prop_string(ctx, -2, name);<br>
duk_pop(ctx);<br>
***

**#define JS_BINDING_NATIVE_ON_OBJECT_WITH_NAME(obj, native, name)**

**Result**  "[object]...[copy object][native object][name]" -> "[object]..."

**Codes**

duk_dup(obj); <br>
duk_push_pointer(ctx, native);<br>
duk_put_prop_string(ctx, -2, name);<br>
duk_pop(ctx);
***


**#define JS_BINDING_FUNC_ON_OBJECT(func, name)**<br>
(we MUST check [some object] if you want to use it)

**Result**  "[some object][func][name]" -> "[some object]"

**Codes**

duk_push_c_function(ctx, func, DUK_VARARGS); <br>
duk_put_prop_string(ctx, -2, name); <br>
***


**#define JS_BIDNING_NATIVE_ON_OBJECT(native)**<br>
(we MUST check [some object] if you want to use it)

**Result**  "[some object][native object][name(##native##)]" -> "[some object]"

**Codes**

duk_push_pointer(ctx, native);<br>
duk_put_prop_string(ctx, -2, "##native##");<br>
***