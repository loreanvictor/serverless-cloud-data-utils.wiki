This package is a helper for working with [data APIs](https://www.serverless.com/cloud/docs/apps/data) of [serverless cloud](https://www.serverless.com/cloud). Serverless data basically is a simple key/value store which also allows querying on multiple
dimensions using alternative access paths. Each object in serverless data has a _key_ (primary access path, primary index) and up to five _labels_ (secondary indexes). Objects can also be part of a collection, which enables querying operations (e.g. less than, partial, etc.).

Serverless data APIs work by default with key expressions and query strings. This can be error-prone, and keeping track of proper namespaces and key expressions can be a headache (imagine a small typo in a namespace or key expression). To address this, `serverless-cloud-data-utils` provides the following primary concepts, that enable consistent and type-safe access and modification of data:

<br>

- [**Indexes**](./indexes) \
  Indexes describe access paths to objects (of potentially different types). They are identified by their namespace, but they can optionally have a label too, which would make them a secondary index. An index basically encapsulates the way an access path of a specific object should be created.
  ```ts
  const primary = buildIndex({ namespace: 'orders' })
  const secondary = buildIndex({ namespace: 'orders-time', label: 'label1' })
  ```

<br>

- [**Queries**](./queries) \
  Queries can be built from indexes and can be either exact (pinpointing to one specific item) or describing potentially multiple objects.
  A query basically encapsulates the way a key expression (query string) and its corresponding options should be created.
  ```ts
  const exactQuery = indexBy(primary).exact(someId)
  const generalQuery = indexBy(secondary).before(someValue).limit(10).reverse()
  ```

<br>

- [**Models**](./models) \
  Models allow hydration of raw database objects into usable and convenient instances.
  ```ts
  class MyModel extends Model<MyModel> { ... }
  ```
  ```ts
  const thing = new MyModel()
  thing.property = 42
 
  await thing.save()
  ```
  Queries can use models to hydrate their results:
  ```ts
  const result = generalQuery.get(MyModel)
  ```

<br><br>

👉 Check out the [README](https://github.com/loreanvictor/serverless-cloud-data-utils#how-to-use) for simple usage examples.

<br><br>