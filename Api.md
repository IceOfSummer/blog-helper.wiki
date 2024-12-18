
## searchPages

搜索所有的页面。

---

**Example:**

```typescript
const pages = searchPages({
    pageDirectory,
    nestedHomePageDirectory,
    searchPattern
})
```

---

**Parameters:**


`pageDirectory` string  **Required**

搜索的根目录，**绝对路径**。

---

`nestedHomePageDirectory` string

首页目录，必须是 `pageDirectory` 的子目录，而且是**绝对路径**。

若指定了 `nestedHomePageDirectory`，在搜索时将会去除对应的目录前缀，并且还会将对应页面元数据 [BaseDatasourceMetadata.isHomePage](https://github.com/IceOfSummer/blog-helper/wiki/Types#BaseDatasourceMetadata)`` 设置为 `true`


---

`searchPattern` string (Default: `./**/*.{md,mdx}`) 

glob 的搜索模式，默认为 `./**/*.{md,mdx}`。

---


**ReturnType: [DatasourceItem](https://github.com/IceOfSummer/blog-helper/wiki/Types#DatasourceItem)**



## createPageSourceBuilder

为页面构建索引。

Example:

```typescript
const pageSourceBuilder = createPageSourceBuilder<BaseDatasourceMetadata>(pages)
```

---

**Parameters:**


`pages` DatasourceItem[]  **Required**

页面标识

---

### addIndex

为页面标识的元数据添加索引。

```Example
pageSourceBuilder
  .addIndex('isHomePage')
  .addIndex('customProps', (val => val.toString()))
```

---

**Parameters:**


`[arg0]` *keyof DatasourceItem.metadata*  **Required**

要为哪个元数据构建索引。

---

`[arg1]` *(val: T) => string* (`T` 是对应元数据的类型)

用于生成索引的键。若 `T` 的类型为 `string` | `number` | `boolean` 时，该参数可选。



### addIndexForArray

同 [addIndex](#addIndex)，只不过该方法专用于数组。

---

**Parameters:**

`[arg0]` *keyof DatasourceItem.metadata*  **Required**

要为哪个元数据构建索引。

---

`[arg1]` *(val: T) => string* (`T` 是对应元数据的类型，是数组元素的类型)

用于生成索引的键。

例如自定义的元数据如下：

```typescript
type Custom = {
  hello: string
}

type MyCustomMetadata = BaseDatasourceMetadata & {
  custom: Custom[]
}
```

此时 `T` 的类型为 `Custom`，而不是 `Custom[]`。

当 `T` 的类型是 `string` | `number` | `boolean` 时，即自定义的元数据类型为 `string[]` | `number[]` | `boolean[]` 时，该参数可选。

### build

创建 `PageSource` 实例。

**ReturnType: [PageSource](https://github.com/IceOfSummer/blog-helper/wiki/Types#DatasourceItem)**

