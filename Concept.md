# Overview

Client sends a ***message*** to an ***api***, which wraps it into a ***context*** and invokes a ***dispatcher*** with it. Context is dispatched to a ***handler*** based on it's type.

The examples below might use the following namespace aliases:

```clojure
(require '[kekkonen.core :as k])
(require '[schema.core :as s])
(require '[plumbing.core :as p])
```

## Context

Context is an immutable map that can contain anything. Keyword-keys should be used if one wants to destructure the context using the plumbing macros, more on that later.

Dispatcher will add two special entries to the context for the handler to use:

* `:kekkonen.core/dispatcher` with the current dispatcher instance
* `:kekkonen.core/handler` holding the meta-data of the current handler instance

## Handler

Handler is a Clojure(Script) function or a Var holding a function. Handlers are be 1-Arity,
consuming the context map and can return anything. Handlers are registered to a dispatcher, which requires
the handler to be identified with both name and type.

* Name is resolved from the handler meta-data `:name` (a keyword or a symbol)
* Type resolution is defined by the dispatcher

The default dispatcher allows only handlers of type `:handler` to be registered. Type is read either from the `:type` or `:handler` meta-data.

Dispatchers also read the following meta-data from handlers:

* `:input` allowed input schema for the context
* `:output` allowed output schema from the handler
* `:description` description of the handler

### Fn handler examples

Vanilla Clojure(Script):

```clojure
(with-meta
  (fn [context]
    (str "hello " context))
  {:name :my-handler
   :type :handler})
```
With a helper fn:

```clojure
(k/handler
  {:name :my-handler}
  (fn [context]
    (str "hello " context)))
```
With a helper fn with input, output and description defined:

```clojure
(k/handler
  {:name :fn-plus
   :description "a description"
   :input {:data {:x s/Int, :y :- s/Int}
   :output {:result s/Int}
  (fn [{{:keys [x y]} :data}]
    {:result (+ x y)}))
```

### Var handler examples

When using Vars, meta-data should be set to Var instead of the Function. `:name` is set automatically by the Clojure compiler. Doc-string will be mapped to `:description`.

```clojure
(defn ^:handler my-handler [context]
  (str "hello " context))
```

With input, output and description defined: 

```clojure
(defn ^:handler defn-plus 
  "a description"
  {:input {:data {:x s/Int, :y s/Int}}
   :output {:result s/Int}}
  [{{:keys [x y]} :data}]
  {:result (+ x y)})
```

### Fnk handler examples

You can also use [Plumbings](https://github.com/Prismatic/plumbing) Schema-aware concise destructuring.

```clojure
(k/handler
  {:name :my-handler}
  (p/fnk [:as context]
    (str "hello " context)))
```

With fnk-input, output and description defined: 

```clojure
(k/handler
  {:name :fnk-plus
   :description "a description"
   :output {:result s/Int}}
  (p/fnk [[:data x :- s/Int, y :- s/Int]]
    {:result (+ x y)}))
```

With fnk-input, fnk-output and description defined (note: anonymous function requires a name here):

```clojure
(k/handler
  {:name :fnk-plus
   :description "a description"}
  (p/fnk f :- {:result s/Int} [[:data x :- s/Int, y :- s/Int]]
    {:result (+ x y)}))
```

### Defnk handler examples

```clojure
(p/defnk ^:handler my-handler [:as context]
  (str "hello " context))
```

With fnk-input, fnk-output and description defined:

```clojure
(p/defnk ^:handler defnk-plus :- {:result s/Int}
  "a description"
  [[:data x :- s/Int, y :- s/Int]]
  {:result (+ x y)})
```

## Dispatcher

## Ring-adapter

## Swagger

## API

## Client