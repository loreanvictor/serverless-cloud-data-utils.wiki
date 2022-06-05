This library is a helper for working with [data APIs](https://www.serverless.com/cloud/docs/apps/data) of [serverless cloud](https://www.serverless.com/cloud). Serverless data is a simple key/value store which also allows querying on multiple
dimensions using alternative access paths. Each object in serverless data has a _key_ (primary access path, primary index) and up to five _labels_ (secondary indexes). Objects can also be part of a collection, which enables querying operations (e.g. less than, partial, etc.).

<br>

> **Why Use This Utility?**
>
> Serverless data APIs work by default with key expressions and query strings. This can be error-prone, and keeping track of proper namespaces and key expressions can be a headache (imagine a small typo in a namespace or key expression). 

<br>

This library provides the following concepts, enabling consistent and type-safe access and modification of data:

<br>

- [**Indexes**](./indexes) \
  Indexes describe access paths to objects (of potentially different types). They can be used to build [queries](./queries) or to inform
[models](./models) on how to update their corresponding database record.
  ```ts
  const primary = buildIndex({ namespace: 'orders' })
  const secondary = buildIndex({ namespace: 'orders-time', label: 'label1' })
  ```

<br>

- [**Queries**](./queries) \
  Queries can be built from indexes and can be either exact (describing a specific item) or can describe potentially multiple objects.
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

<br>

- [**Shadow Keys**](./shadow-keys) \
  [Serverless Data](https://www.serverless.com/cloud/docs/apps/data) only allows a single primary index and 5 secondary indexes. This can be particularly limiting for specific use cases. To work around this limitation, we can maintain _shadow copies_ of a record that hold the same data but are indexed differently, allowing us to search them by more dimensions than what the limit offers (at the expense of storage and write performance).

  [Models](./models) have a feature called _shadow keys_, which allow describing the alternative indexes for these shadow copies and letting the library taking care of the rest.
  ```ts
  const TaggedId = tag => buildIndex({ namespace: `item_${tag}` })
  
  class MyModel extends Model {
    id: string
    tags: string[]

    ...

    shadowKeys() {
      return this.tags.map(tag => [ TaggedId(tag).exact(this.id) ])
    }
  }
  ```

<br><br>

👉 Check out the [README](https://github.com/loreanvictor/serverless-cloud-data-utils#how-to-use) for simple usage examples.

<br><br>