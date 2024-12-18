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


`id` string

目前实现是页面的访问路径，**即该 id 非固定, 当文件路径修改后, id也会跟着修改!**

---

`type` string

文件类型，例如 `md`、`mdx` 等。

---

`filepath` string

文件绝对路径

---

`metadata` UserData

页面元数据。建议：自定义的元数据类型应该只能通过不读取文件内容获取。

## BaseDatasourceMetadata

页面标识元数据，通常只会包含在不读取文件的前提下获取的数据。

```
type BaseDatasourceMetadata = {
  isHomePage?: boolean,
  visitPath: WebVisitPath /* string[] */
}
```

**Description:**

`isHomePage` boolean

是否为首页页面。

---

`visitPath` WebVisitPath

`WebVisitPath` 为 `string[]` 的别名，标识页面的网页访问路径。
