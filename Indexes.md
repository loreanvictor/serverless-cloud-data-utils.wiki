Each object stored in [Serverless Data](https://www.serverless.com/cloud/docs/apps/data) can be accessed and referenced either through a primary index or up to five secondary indexes (called labels). For example, a stored object might look like this:

```ts
{
  id: 'some-hash',
  name: 'john',
  department: 'dev',
  joinedAt: '2021-12-03T11:39:46.222Z',
  interests: [ ... ],
  ...
}
```

If you want to be able to access and query this record via its `id`, `name`, `department` and `joinedAt` fields, you would need to store it with index meta data that schematically looks like this:

```ts
{
  key: 'some-hash',
  labels: {
    label1: 'john',
    label2: 'dev',
    label3: '2021-12-03T11:39:46.222Z'
  }
}
```

<br>

You can represent these indexes using the [`buildIndex()`](./indexes) function:
```ts
import { buildIndex, timekey } from 'serverless-cloud-data-utils'

//
// this is the primary index
//
const Id = buildIndex({})

//
// these are the secondary indexes
//
const Name = buildIndex({ label: 'label1' })
const Department = buildIndex({ label: 'label2' })
const JoinedAt = buildIndex({ label: 'label3', converter: timekey })
```

<br>

It is highly recommended to use namespaces for your indexes to avoid collision between different data types. This also enables querying
your records using operators (e.g. less than, between, partial match, etc):

```ts
import { buildIndex, timekey } from 'serverless-cloud-data-utils'

//
// this is the primary index
//
const Id = buildIndex({ namespace: 'users' })

//
// these are the secondary indexes
//
const Name = buildIndex({ namespace: 'users', label: 'label1' })
const Department = buildIndex({ namespace: 'users', label: 'label2' })
const JoinedAt = buildIndex({ namespace: 'users', label: 'label3', converter: timekey })
```

> 💡 The `converter` option used for `JoinedAt` index because not all strings are valid for index values, so illegal values
> must be converted to some legal value instead. For example, `timekey` utility converts standard date strings into a legal format.

<br>

With these indexes, you can now create [queries](./queries) to access records:

```ts
import { indexBy } from 'serverless-cloud-data-utils'

const john =
  await indexBy(Id)
  .exact('some-hash')
  .resolve()

const allJohns =
  await indexBy(Name)
  .startsWith('john')
  .resolve()

const devGuys =
  await indexBy(Department)
  .exact('dev')
  .resolve()

const newerGuys =
  await indexBy(JoinedAt)
  .after(john.joinedAt)
  .reverse()
  .resolve()
```
> 💡 In this example we used `.resolve()` method, which returns [raw responses](https://www.serverless.com/cloud/docs/apps/data#response-formats) from serverless data API. It is highly recommended to use a [Model](./models) for hydration instead.

<br><br>