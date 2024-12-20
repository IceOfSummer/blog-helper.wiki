## DatasourceItem

一个轻量级的页面标识。

```typescript
type DatasourceItem<UserData extends BaseDatasourceMetadata = BaseDatasourceMetadata> = {
  id: string
  type: string
  filepath: string
  metadata: UserData
}
```

**Description:**


`id` string **Required**

目前实现是页面的访问路径，**即该 id 非固定, 当文件路径修改后, id也会跟着修改!**

---

`type` string **Required**

文件类型，例如 `md`、`mdx` 等。

---

`filepath` string **Required**

文件绝对路径

---

`metadata` *UserData extends [BaseDatasourceMetadata](#basedatasourcemetadata)* **Required**

页面元数据。

## BaseDatasourceMetadata

页面标识元数据，通常只会包含在不读取文件的前提下获取的数据。

```typescript
type BaseDatasourceMetadata = {
  isHomePage?: boolean,
  visitPath: WebVisitPath /* string[] */
}
```

**Description:**

`isHomePage` boolean

是否为首页页面。

---

`visitPath` WebVisitPath **Required**

`WebVisitPath` 为 `string[]` 的别名，标识页面的网页访问路径。


## PageSource

页面数据源。

```typescript
type PagesSource<T extends BaseDatasourceMetadata> = {
  getById: (id: DatasourceItem<T>['id']) => DatasourceItem<T> | undefined
  getByIndex: <Key extends keyof T>(index: keyof T, key: T[Key]) => DatasourceItem<T>[]
  listAll: () => DatasourceItem<T>[]
}
```

**Description:**


`getById`

根据 `id` 获取页面。

---

`getByIndex`

根据索引获取对应的页面。

---

`listAll`

列出所有页面


## HexoDatasourceConfig

hexo 数据源配置。

```typescript
type HexoDatasourceConfig = {
    rootDirectory: string
    pageDirectory: string
    homePageDirectory: string
    staticResourceDirectory: string
    configFileName?: string
}
```

**Description:**

`rootDirectory` string **Required**

Hexo 博客的根目录

---

`pageDirectory` string **Required**

存放页面(markdown)的目录，相对于 `rootDirectory` 的路径。

---

`homePageDirectory` string **Required**

存放首页页面(markdown)的目录，相对于 `rootDirectory` 的路径。

---

`staticResourceDirectory` string  **Required**

存放静态资源的目录，相对于 `rootDirectory` 的路径。目前不支持 markdown 和 静态资源混放的操作！

---

`configFileName` string (Default: `_config.yaml`)

配置文件名称。

## Markdown

被读取过的 markdown。

```typescript
type Markdown<T = unknown> = {
  metadata: T
  content: string
}
```

**Description:**

`metadata` T

markdown 顶部的元数据，如果用户没有提供任何元数据，则该值为一个空对象。

一个常见的带元数据的 markdown 格式如下：

```markdown
---
title: my page
date: 2020/11/11 11:11
---

hello world!
```

元数据为:

```json
{
    "title": "my page",
    "date": "2020/11/11 11:11"
}
```

---

`content` string **Required**

markdown 原始内容，不会包括顶部的元数据。

---


## StaticResource

静态资源。

```typescript
type StaticResource = {
  base64: string
  contentType: string
}
```

**Description:**

`base64` string **Required**

文件的 base64 格式的数据。

---

`contentType` string **Required**

文件的类型，可以直接用于响应头，非文件后缀。