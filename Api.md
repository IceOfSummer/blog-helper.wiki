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
  .addIndex('isHomePage')
  .addIndexForArray('tags')
  .build()
```

---

**Parameters:**


`pages` [DatasourceItem](https://github.com/IceOfSummer/blog-helper/wiki/Types#DatasourceItem)[]  **Required**

页面标识

---

### addIndex

为页面标识的元数据添加索引。

**Example:**

```
pageSourceBuilder
  .addIndex('isHomePage')
  .addIndex('customProps', (val => val.toString()))
```

更多例子可以查阅: [index.test.ts](https://github.com/IceOfSummer/blog-helper/blob/6250f5187edd06f4d38b19896e65f0cf3dc35c3f/blog-helper/__tests__/holder/index.test.ts)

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

当 `T` 的类型是 `string` | `number` | `boolean` 时，即自定义的元数据类型为 `string[]` | `number[]` | `boolean[]` 时，该 参数可选。

### build

创建 `PageSource` 实例。

**ReturnType: [PageSource](https://github.com/IceOfSummer/blog-helper/wiki/Types#PageSource)**

## HexoDatasource

**TypeDefine:**

```typescript
declare class HexoDatasource<PageMetadata extends HexoBasePageMetadata> implements CommonBlogDatasource<PageMetadata, CommonMetadata> {
    constructor(config: HexoDatasourceConfig);
    getPageByWebVisitPath(url: WebVisitPath): DatasourceItem<CommonMetadata> | undefined;
    getConfig<T = Record<string, unknown>>(): Promise<T>;
    pageHomePosts(page?: number | undefined, size?: number | undefined): Promise<DatasourceItem<CommonMetadata>[]>;
    homePostSize(): Promise<number>;
    getAllPages(): Promise<DatasourceItem<CommonMetadata>[]>;
    getAllStaticResource(): Promise<DatasourceItem[]>;
    readContent(url: WebVisitPath): Promise<Markdown<PageMetadata> | undefined>;
    readStaticResourceByWebUrl(url: WebVisitPath): Promise<StaticResource | undefined>;
    getTagMapping(): Promise<Map<Tag, DatasourceItem<CommonMetadata>[]>>;
    getCategoriesMapping(): Promise<Map<Tag, DatasourceItem<CommonMetadata>[]>>;
}
```

**Constructor:**

`config` [HexoDatasourceConfig](https://github.com/IceOfSummer/blog-helper/wiki/Types#HexoDatasource) **Required**

### getPageByWebVisitPath

根据页面访问路径获取页面标识。

**Parameters:**

`[args0]` WebVisitPath **Required**

页面访问路径。

### getConfig

获取 hexo 配置，该方法将会读取 [HexoDatasourceConfig.configFileName](https://github.com/IceOfSummer/blog-helper/wiki/Types#HexoDatasource) 指定的配置文件。

该方法没有对数据进行任何检查，请自行确保数据类型安全！

### homePostSize

返回首页页面的数量。

### getAllPages

获取所有页面的标识。

### getAllStaticResource

获取所有静态资源

### readContent

根据文件访问路径读取页面内容。

**Parameters:**

`[args0]` WebVisitPath **Required**

页面访问路径。

---

**ReturnType:** [Markdown](https://github.com/IceOfSummer/blog-helper/wiki/Types#Markdown)

### readStaticResourceByWebUrl

根据文件访问路径获取静态资源内容。

**Parameters:**

`[args0]` WebVisitPath **Required**

页面访问路径。

---

**ReturnType:** [StaticResource](https://github.com/IceOfSummer/blog-helper/wiki/Types#StaticResource)

### getTagMapping

获取所有 tag 映射。返回的 `Map` 中，`Key` 是 tag 的名称， `Value` 则是对应页面的标识符。

### getCategoriesMapping

获取所有 categories 映射。返回的 `Map` 中，`Key` 是 tag 的名称， `Value` 则是对应页面的标识符。