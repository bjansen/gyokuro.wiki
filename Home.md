Welcome to the gyokuro wiki! Here you will find everything you need to know about your new favorite web framework ;-)

## Simple routing

Simple routing is available with `get()` and `post()`:

```ceylon
import com.github.bjansen.gyokuro {
    get,
    post
}

get("/hello", (request, response) => "Hello world");
post("/hello", (request, response) => "Hello POST world");

// starts a web server listening by default on 0.0.0.0:8080
Application().run();
```

This binds a **path** to a request **handler** for a given
HTTP **method**.

## Binding parameters

If `Anything(Request, Response)` handlers are not enough for your needs,
you can choose to declare handlers accepting custom parameters, for which
gyokuro will try to bind values from GET/POST data:

```ceylon
String bindEverything(Integer qty, String? what, String but = "binding")
    => "I got ``qty`` ``what else "problems"``, but ``but`` ain't one.";

get("/complain", `bindEverything`);
```

Not that in this case, you need to give `get()` a 
[`Function`](http://modules.ceylon-lang.org/repo/1/ceylon/language/1.2.0/module-doc/api/meta/model/Function.type.html) instead of
a function reference. This is because gyokuro needs to query the function's
metamodel in order to bind parameters correctly. Hopefullt

gyokuro can bind `String`s, `Integer`s, `Boolean`s and `Float`s. Optional types
are supported, just like default values: in both case, the handler can still be
called if no GET/POST value with this name exists. Hopefully, this just means
that you have to put single backticks around the handler name.

In case the request data contains an array of values, it is possible to bind it
to a `List` of `String`s, `Integer`s, `Boolean`s or `Float`s (other type arguments
are not supported):

```ceylon
shared void handler(List<String> names, List<Integer> ages) {
}
```

## Special parameters

In addition to binding request parameters by name, gyokuro can also inject
"special parameters" by type:

* a `ceylon.net.http.server::Request`
* a `ceylon.net.http.server::Response`

## halt()

Sometimes you want to interrupt a handler immediately, for example because
something was not found in the database and there is no point in going further,
or because the user is not supposed to access the current handler.
A common behavior in this case is to return a specific status code and message
in the HTTP response. This can be easily done with `halt()`:

```ceylon
shared String findAuthor(Integer id) {
    return authorDao.findById(id)?.name else halt(404, "Author not found");
}
```

In the above example, if no author with the given id can be found in the database,
the handler will be interrupted immediately, and the response will be modified
to have a code `404` and a message `"404 - Author not found"`.

`halt()` can be used anywhere in the handler:

```ceylon
shared void newAuthor(String name) {
    if (authorAlreadyExists(name)) {
        halt(500);
    }
    value author = ...
}
```