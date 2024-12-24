
## For Next.js users

If you are using Next.js to build your blog, we strongly suggest implementing this interface:


```typescript
interface BlogService {
  /**
   * get config
   */
  getConfig(): Promise<Readonly<DataSourceConfig>>
  /**
   * page home posts
   * @param page Page numbers start from 0.
   * @param size Page size.
   */
  pageHomePosts(page?: number, size?: number): Promise<Readonly<Post[]>>

  /**
   * {@link BlogDataSource#pageHomePosts} Total home post size.
   */
  homePostSize(): Promise<number>

  /**
   * Get all pages, include the home page.
   */
  getAllPagesUrl(): Promise<Readonly<Array<DatasourceItem>>>

  /**
   * Get all static resources.
   */
  getAllStaticResource(): Promise<Readonly<DatasourceItem[]>>
  /**
   * Get page by web visit url.
   * @param url url
   */
  getPageByWebUrl(url: WebVisitPath): Promise<Readonly<Post> | undefined>
  /**
   * Get static resource by web visit url.
   */
  getStaticResourceByWebUrl(url: WebVisitPath): Promise<Readonly<StaticResource> | undefined>
  /**
   * Get the tags mapping
   */
  getTagMapping(): Promise<Map<Tag, DatasourceItem<CommonMetadata>[]>>

  /**
   * Get the categories mapping
   */
  getCategoriesMapping(): Promise<Map<Category, DatasourceItem<CommonMetadata>[]>>
}
```

This interface covers all necessary method, it's enough to build a basic blog.

`Post` is a type-safe [Markdown](https://github.com/IceOfSummer/blog-helper/wiki/Types#markdown). Do not use [Markdown](https://github.com/IceOfSummer/blog-helper/wiki/Types#markdown) in your blog directly, it is not type safe!


## Add cache

We suggest to enable the TypeScript decorator:

```json
{
    "compilerOptions": {
        "experimentalDecorators": true
    }
}
```

After that, you can use our decorator to cache the method's return value:

```typescript
import { cached } from 'blog-helper'
class Greeter {
    greeting: string;
    constructor(message: string) {
        this.greeting = message;
    }

    @cached()
    greet(): String {
        return "Hello, " + this.greeting;
    }


    @cached({ onlySingleValue: true })
    getConfig(): Record<string, string> {
        return {
            // ...
        }
    }

}
```

The return value of `greet` will be cached. The cache key will be generated automatically; you can also specify it in the config.


