## 对于 Next.js 博客的建议

如果您正在使用 Next.js 构建博客，强烈建议您实现如下接口：

```typescript
interface BlogService {
  /**
   * 获取配置
   */
  getConfig(): Promise<Readonly<DataSourceConfig>>
  /**
   * 分页获取用于首页展示的博客文章.
   * @param page 从0开始的页码
   * @param size 每页大小
   */
  pageHomePosts(page?: number, size?: number): Promise<Readonly<Post[]>>

  /**
   * {@link BlogDataSource#pageHomePosts} 的总博客文章数量
   */
  homePostSize(): Promise<number>

  /**
   * 获取所有文章，包括首页的文章
   * <ul>
   *   <li>k: 访问路径</li>
   *   <li>v: 静态资源</li>
   * </ul>
   */
  getAllPagesUrl(): Promise<Readonly<Array<DatasourceItem>>>

  /**
   * 获取所有静态资源.
   * @return {} 静态资源
   * <ul>
   *   <li>k: 访问路径, see: {@link StaticResource#accessPath}</li>
   *   <li>v: 静态资源</li>
   * </ul>
   */
  getAllStaticResource(): Promise<Readonly<DatasourceItem[]>>
  /**
   * 根据访问路径获取Post
   * @param url url
   */
  getPageByWebUrl(url: WebVisitPath): Promise<Readonly<Post> | undefined>
  /**
   * 根据访问路径获取静态资源
   * @return base64 文件内容
   */
  getStaticResourceByWebUrl(url: WebVisitPath): Promise<Readonly<StaticResource> | undefined>
  /**
   * 获取标签下对应的所有 Post
   */
  getTagMapping(): Promise<Map<Tag, DatasourceItem<CommonMetadata>[]>>

  /**
   * 获取某个分类下对应的所有 Post
   */
  getCategoriesMapping(): Promise<Map<Category, DatasourceItem<CommonMetadata>[]>>
}
```

该接口涵盖了所有必要方法，已足够您构建一个基础的博客。

`Post` 是一个类型安全的 [Markdown](https://github.com/IceOfSummer/blog-helper/wiki/Types#markdown)。您不应该直接使用 [Markdown](https://github.com/IceOfSummer/blog-helper/wiki/Types#markdown)，因为它是类型不安全的。


## 添加缓存

推荐打开 TypeScript 的装饰器：

```json
{
    "compilerOptions": {
        "experimentalDecorators": true
    }
}
```

之后可以直接使用本库内置的缓存装饰器：

```typescript
import { cached } from 'blog-helper'
class Greeter {
    greeting: string;
    constructor(message: string) {
        this.greeting = message;
    }

    @cached()
    greet() {
        return "Hello, " + this.greeting;
    }
}
```

此时 `greet` 方法的返回值将会被缓存，缓存的键将会自动计算，也可以通过参数替换默认的计算方法。


