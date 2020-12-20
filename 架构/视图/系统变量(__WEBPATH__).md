普通的模板变量需要首先赋值后才能在模板中输出，但是系统变量则不需要，可以直接在模板中输出。__WEBPATH__是用来获取项目的根目录。
示例：

```html
<script src="{$__WEBPATH__}/static/common/js/roubSite.js"></script>
```
