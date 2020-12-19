路由是用来规划请求的访问地址，在访问地址和实际类和方法建立一个路由规则。
RoubSite强制使用路由，路由规则如下（了解即可，当你访问一个不存在的控制器或方法时，框架会告诉你对应的控制器和方法是什么）：
| 访问地址                   | 对应控制器（类）                  | 对应方法                  |
|------------------------|---------------------------|-----------------------|
| 工程名/模块名/roubsite       | 模块包.action.RoubsiteAction | public void execute() |
| 工程名/模块名/roubsite/index | 模块包.action.RoubsiteAction | public void doIndex() |

