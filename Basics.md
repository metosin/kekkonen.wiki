# Basics

Kekkonen offers a multimethod-like dispatch for tagged Clojure functions, the *handlers*. Handlers are linked
to *virtual namespaces* and explicitely registered to a *dispatcher*, which compiles a dispatch tree together with
*transformers*, *type-resolver*, *coercion matchers*, *user-meta-handlers* and an dispatcher state, the *context*.

Clients create message *contexts* and send them to the dispatcher, which finds the correct handler for the message
(dispatcher based on the fully qualified virtual name of the handler, called *action*), runs all declared context
validation rules, transformations and state merging before invoking the handler with the transformed context.

Clients can also dry-run messages against handlers - input & user-meta validation rules are executed, `nil` is returned
if the context could be executed against a handler.

Dispatcher also exposes all meta-data of the handlers to the clients - including input & output schemas, all (nested)
declared rules etc. Clients can also list all or available handlers, based on the given client context.

![swagger-example](https://raw.githubusercontent.com/wiki/metosin/kekkonen/basics.png)

The examples below might use the following namespace aliases:

```clj
(require '[kekkonen.core :as k])
(require '[schema.core :as s])
(require '[plumbing.core :as p])
```

For full set of features, read the [source](https://github.com/metosin/kekkonen/blob/master/src/kekkonen/core.clj) and
the [tests](https://github.com/metosin/kekkonen/blob/master/test/kekkonen/core_test.clj).

## Context

Context is an immutable map that can contain anything. Keyword keys should be used if one want to use the smart
destructuring of the Plumbing library. There are several different logical contexts:

* client context: created by the client as a message to be send to the dispatcher
* dispatcher context: a dispatcher-level default state to be deep-merged to a client context when dispatching
* execution context: enriched final context that is send to the handler

Dispatcher will add two special entries to the (execution) context for the handler to use:

* `:kekkonen.core/dispatcher` with the current dispatcher instance
* `:kekkonen.core/handler` holding the meta-data of the current handler instance

these can be used for context forwaring, creating external api-docs etc.

### simple example

```clj
; a handler consuming an execution context
(p/defnk ^:handler inc!
  "increments a counter by [:data :x]"
  [[:data x :- s/Int]
   [:components counter]]
  (swap! counter + x))

; dispatcher with dispatcher context
(def dispatcher (k/dispatcher {:handlers {:api #'inc!}
                               :context {:components {:counter (atom 0)}}}))

; client contexts
(k/invoke dispatcher :api/inc! {:data {:x 1}}) ; -> 1
(k/invoke dispatcher :api/inc! {:data {:x 10}}) ; -> 11
(k/invoke dispatcher :api/inc! {:data {:x -11}}) ; -> 0

; at runtime, the execution context looks ~like this:

; {:components {:counter #<Atom@329005e9: 0>}
;  :data {:x 1}
;  :kekkonen.core/dispatcher ...
;  :kekkonen.core/handler {:action :api/inc!,
;                          :all-user []
;                          :description "increments a counter by [:data :x]"
;                          :function ...
;                          :input {:components {:counter Any, Keyword Any}
;                                  :data {:x Integer, Keyword Any}
;                                  Keyword Any}
;                          :name :inc!
;                          :ns :api
;                          :ns-user []
;                          :output Any
;                          :source-map {:column 1
;                                       :file "/Users/tommi/projects/metosin/kekkonen/test/kekkonen/tutorial.clj"
;                                       :line 124
;                                       :name inc!
;                                       :ns kekkonen.tutorial}
;                          :type :handler
;                          :user {}}}
```

## Handler

Handler is a Clojure(Script) function or a Var holding a function. Handlers are be 1-Arity,
consuming the context map and can return anything. Handlers are registered to a dispatcher, which requires
the handler to be identified with both name and type.

* Name is resolved from the handler meta-data `:name` (a keyword or a symbol)
* Type resolution is defined by the dispatcher

The default dispatcher allows only handlers of type `:handler` to be registered. Type is read either from the `:type`
or `:handler` meta-data.

Dispatchers also read the following meta-data from handlers:

* `:input` allowed input schema for the context
* `:output` allowed output schema from the handler
* `:description` description of the handler

### Fn handler examples

Vanilla Clojure(Script):

```clj
(with-meta
  (fn [context]
    (str "hello " context))
  {:name :my-handler
   :type :handler})
```
With a helper fn:

```clj
(k/handler
  {:name :my-handler}
  (fn [context]
    (str "hello " context)))
```
With a helper fn with input, output and description defined:

```clj
(k/handler
  {:name :fn-plus
   :description "a description"
   :input {:data {:x s/Int, :y s/Int}}
   :output {:result s/Int}}
  (fn [{{:keys [x y]} :data}]
    {:result (+ x y)}))
```

### Var handler examples

When using Vars, meta-data should be set to Var instead of the Function. `:name` is set automatically by the Clojure
compiler. Doc-string will be mapped to `:description`.

```clj
(defn ^:handler my-handler [context]
  (str "hello " context))
```

With input, output and description defined: 

```clj
(defn ^:handler defn-plus 
  "a description"
  {:input {:data {:x s/Int, :y s/Int}}
   :output {:result s/Int}}
  [{{:keys [x y]} :data}]
  {:result (+ x y)})
```

### Fnk handler examples

You can also use [Plumbings](https://github.com/Prismatic/plumbing) Schema-aware concise destructuring.

```clj
(k/handler
  {:name :my-handler}
  (p/fnk [:as context]
    (str "hello " context)))
```

With fnk-input, output and description defined: 

```clj
(k/handler
  {:name :fnk-plus
   :description "a description"
   :output {:result s/Int}}
  (p/fnk [[:data x :- s/Int, y :- s/Int]]
    {:result (+ x y)}))
```

With fnk-input, fnk-output and description defined (note: anonymous function requires a name here):

```clj
(k/handler
  {:name :fnk-plus
   :description "a description"}
  (p/fnk f :- {:result s/Int} [[:data x :- s/Int, y :- s/Int]]
    {:result (+ x y)}))
```

### Defnk handler examples

```clj
(p/defnk ^:handler my-handler [:as context]
  (str "hello " context))
```

With fnk-input, fnk-output and description defined:

```clj
(p/defnk ^:handler defnk-plus :- {:result s/Int}
  "a description"
  [[:data x :- s/Int, y :- s/Int]]
  {:result (+ x y)})
```

## Namespaces & collecting handlers

Kekkonen introduces a concept called (virtual) namespace for organizing the handlers. Normal clojure namespaces
are not used, as they would create a tight coupling between the client and the actual handler implementation and thus
would make refactoring harder.

Virtual namespaces are defined by the `kekkonen.core/Namespace` record, which has a keyword name and extra meta-data
map on it. The whole namespace tree is a nested map with `Namespace`s as keys and either handlers or subnamespaces as
values.

```clj
; a simple namespace
(def api-ns (k/namespace {:name :api}))

; namespace with custom meta-data (just for admins)
(def admin-ns (k/namespace {:name :admin ::roles #{:admin}}))

(def reset-db!
  (k/handler
    {:name :reset-db!}
    (fn [context] "resetted db!")))

; a namespace tree
(def handlers {api-ns {admin-ns reset-db!}})
```

Dispatcher calls `kekkonen.core/Collector` protocol to process the namespace tree: namespace names are used to build
the fully-qalified dispatch value for the handlers, called `:action`. All namespace meta-datas are added to all
handlers under them. Collection process returns a map of action->handler that is used for the dispatching.

There are some handy extensions for the `Collector` that help in building the namespace tree:

* `AFunction` collects a anonymous function as a handler
* `Var` collects a defn(k) handler
* `Symbol` collects all public defn(k) handlers from a namespace
* `Keyword` creates a `Namespace` out of the given value with empty meta-data
* `PersistentVector` collects every (handler) on the vec
* `IPersistentMap` collects keys as namespaces and values as what they represent

### More complete example of a namespace tree:

```clj
; namespace with custom meta-data (just for admins)
(def admin-ns (k/namespace {:name :admin ::roles #{:admin)

(def handlers 
  {:api 
    {:public 
      {:boss #'boss-move ; just one Var 
       :user [#'add-user! #'remove-user! #'get-user] ; collect Var handlers
       :math 'my-app.handlers.math ; namespace defn(k) scan
       :common (k/handler 
                 {:name :ping) 
                 (fn [_] (ok {:ping "pong") ; inlined fn handler
    admin-ns {:es 'my-app.admin.elasticseach
              :users 'my-app.admin.user}})
```

which would create the following fully-qualified actions (mapped to handlers):

```clj
:api.public.boss/boss-move
:api.public.user/add-user!
:api.public.user/remove-user!
:api.public.user/get-user
:api.public.math/... 
:api.public.common/ping
:admin.es/...                 ; all with extra meta {::roles #{:admin}}
:admin.users/...              ; all with extra meta {::roles #{:admin}}

```

## Dispatcher

Dispatcher is the core concept of Kekkonen and implemented as a immutable Map. One can create a dispatcher with
`(k/dispatcher options)` function. The following options are available:

* `:handlers` a map containing the namespace-tree of handlers
* `:context` *(optional)* initial state for the dispatcher, request contexts are deep-merged with this
* `:type-resolver` *(optional)* a function to verify if the proposed handler is accepted
* `:transformers` *(optional)* request context transformers (function of context->context)
* `:coercion` -> `:input`, `:output` *(optional)* overridable coercion matchers for both input & output
* `:user` (optional) an explicit map of all valid extra meta-data keys and functions how to process them

Both the schema and default for the options are found in
[kekkonen.core](https://github.com/metosin/kekkonen/blob/master/src/kekkonen/core.clj) namespace.

### Simplest possible dispatcher

```clj
(def dispatcher (k/dispatcher {:handlers {:api (k/handler {:name :echo} identity)))])
```

##

Next up, [Apis](https://github.com/metosin/kekkonen/wiki/Apis)
