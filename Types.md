## DatasourceItem

A light page identifier.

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

It is the web visit path for the current implementation, which means **the ID is not stable and will change to follow the real file path**.

---

`type` string **Required**

File types, such as `md`, `mdx`, etc.

---

`filepath` string **Required**

The absolute path of the identifier.

---

`metadata` *UserData extends [BaseDatasourceMetadata](#basedatasourcemetadata)* **Required**

Page metadata. To avoid out of memory, please put lightweight data here.


## BaseDatasourceMetadata

Base page metadata.


```typescript
type BaseDatasourceMetadata = {
  isHomePage?: boolean,
  visitPath: WebVisitPath /* string[] */
}
```

**Description:**

`isHomePage` boolean

Declare whether is page is home page.

---

`visitPath` WebVisitPath **Required**

`WebVisitPath` is an alias of `string[]`, it is the web visit path.


## PageSource

Page data source.

```typescript
type PagesSource<T extends BaseDatasourceMetadata> = {
  getById: (id: DatasourceItem<T>['id']) => DatasourceItem<T> | undefined
  getByIndex: <Key extends keyof T>(index: keyof T, key: T[Key]) => DatasourceItem<T>[]
  listAll: () => DatasourceItem<T>[]
}
```

**Description:**


`getById`

Get page by `id`.

---

`getByIndex`

Get pages by index.

---

`listAll`

List all pages.

## HexoDatasourceConfig

Hexo data source config.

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

The root directory of Hexo.

---

`pageDirectory` string **Required**

The directory to save pages(Markdown). A path relative to `rootDirectory`, must nested in `rootDirectory`.

---

`homePageDirectory` string **Required**

The directory to save home pages(Markdown). A path relative to `rootDirectory`, must nested in `rootDirectory`.

---

`staticResourceDirectory` string  **Required**

The directory to save static resources. A path relative to `rootDirectory`, must nested in `rootDirectory`.


---

`configFileName` string (Default: `_config.yaml`)

The config file name of Hexo.

## Markdown

A parsed markdown.

```typescript
type Markdown<T = unknown> = {
  metadata: T
  content: string
}
```

**Description:**

`metadata` T

The metadata located at the top of Markdown. If user haven't provide this, it will be an empty object.

A common markdown format with metadata is as follows:

```markdown
---
title: my page
date: 2020/11/11 11:11
---

hello world!
```

The metadata is:

```json
{
    "title": "my page",
    "date": "2020/11/11 11:11"
}
```

---

`content` string **Required**

The original content of Markdown, not include the top metadata.

---


## StaticResource

Static resource.

```typescript
type StaticResource = {
  base64: string
  contentType: string
}
```

**Description:**

`base64` string **Required**

File base64 data.

---

`contentType` string **Required**

File content type, can be used in response header directly.