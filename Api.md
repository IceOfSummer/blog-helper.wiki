## searchPages

Search all pages.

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

The root directory，**absolute path**。

---

`nestedHomePageDirectory` string

Home page directory must be nested in `pageDirectory` and **absolute path**.

We will trim the correspondence prefix and set the metadata [BaseDatasourceMetadata.isHomePage](https://github.com/IceOfSummer/blog-helper/wiki/Types#BaseDatasourceMetadata) to `true` if you specify this property.

---

`searchPattern` string (Default: `./**/*.{md,mdx}`)

The search pattern of glob, default is `./**/*.{md,mdx}`。

---

**ReturnType: [DatasourceItem](https://github.com/IceOfSummer/blog-helper/wiki/Types#DatasourceItem)**



## createPageSourceBuilder

Build index for pages.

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

Page identifiers.

---

### addIndex


Add index for page identifiers.

**Example:**

```
pageSourceBuilder
  .addIndex('isHomePage')
  .addIndex('customProps', (val => val.toString()))
```

See [index.test.ts](https://github.com/IceOfSummer/blog-helper/blob/6250f5187edd06f4d38b19896e65f0cf3dc35c3f/blog-helper/__tests__/holder/index.test.ts) for more details.

---

**Parameters:**


`[arg0]` *keyof DatasourceItem.metadata*  **Required**

The metadata property name for which you want to build an index.

---

`[arg1]` *(val: T) => string* (`T` is type of the metadata)

A callback to generate the index key. It's optional if the type of `T` is `string` | `number` | `boolean`.



### addIndexForArray

Same as [addIndex](#addIndex)，but this is used for array.

---

**Parameters:**

`[arg0]` *keyof DatasourceItem.metadata*  **Required**

The metadata property name for which you want to build an index.

---

`[arg1]` *(val: T) => string* (`T` is type of the metadata, it's the type of array element)

A callback to generate the index key. It's optional if the type of `T` is `string` | `number` | `boolean`.

As a example, if we have a metadata like this：

```typescript
type Custom = {
  hello: string
}

type MyCustomMetadata = BaseDatasourceMetadata & {
  custom: Custom[]
}
```

Now, the type of `T` is `Custom`, not `Custom[]`。

This parameter is optional when `T` is `string` | `number` | `boolean`, that is, your custom metadata type is `string[]` | `number[]` | `boolean[]`.

### build

Create `PageSource` instance.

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

Get [DatasourceItem](https://github.com/IceOfSummer/blog-helper/wiki/Types#DatasourceItem) by visit url.

**Parameters:**

`[args0]` WebVisitPath **Required**

Web visit url.

### getConfig

Get the Hexo config. This method will read the file located at the location specified by  [HexoDatasourceConfig.configFileName](https://github.com/IceOfSummer/blog-helper/wiki/Types#HexoDatasource).

We don't have any type check for the return value; please check it yourself!

### homePostSize

Return the home page size.

### getAllPages

Get all page identifiers.

### getAllStaticResource

Get all static resources.

### readContent

Read the blog file and split the top metadata of the markdown.


**Parameters:**

`[args0]` WebVisitPath **Required**

Page web visit path.

---

**ReturnType:** [Markdown](https://github.com/IceOfSummer/blog-helper/wiki/Types#Markdown)

### readStaticResourceByWebUrl

Read static resource by visit path.

**Parameters:**

`[args0]` WebVisitPath **Required**

Resource web visit path.

---

**ReturnType:** [StaticResource](https://github.com/IceOfSummer/blog-helper/wiki/Types#StaticResource)

### getTagMapping

Get the tags mapping. In the returned map, `Key` is the tag name and `Value` are page identifiers.


### getCategoriesMapping

Get the categories mapping. In the returned map, `Key` is the tag name and `Value` are page identifiers.