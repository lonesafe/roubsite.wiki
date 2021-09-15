普通的模板变量需要首先赋值后才能在模板中输出，但是系统变量则不需要，可以直接在模板中输出。__WEBPATH__是用来获取项目的根目录、__FULLWEBPATH__是用来获取项目的完整路径（带着http://）。
示例：

```html
<script src="{$__WEBPATH__}/static/common/js/roubSite.js"></script>
<script src="{$__FULLWEBPATH__}/static/common/js/roubSite.js"></script>
```
上面的代码在模板解析后分别输出(roubsite是我测试时使用的项目名)
```html
<script src="/roubsite/static/common/js/roubSite.js"></script>
<script src="http://127.0.0.1:8080/roubsite/static/common/js/roubSite.js"></script>
```