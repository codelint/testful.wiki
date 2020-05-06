### 简介：testful是一个由笔者编写的测试框架，简单来说，是为了自动化测试rest api的工具。主要支持测试http api以json为交互的数据格式。该框架使用javascript编写基于nodejs平台。

假定：工作目录为: $DIR

1. 安装testful
> npm install -g testful

2. 服务器配置文件**($DIR/server.context.json)**
> {  
>     "host": "localhost",  
>     "port": 5555,  
>     "timeout": 500,  
>     "encoding": "utf8"  
> }

3. 测试用例文件**($DIR/*.case.js)**
`
> vi $DIR/demo.case.js  
>     
> module.exports = {  
>     "测试用例1：测试GET HTTP": {  
>         input: {  
>             method: "GET",    
>             path:"/api/for/test/get",  
>             headers: {  
>                 "content-type": "application/json"  
>             }  
>         },  
>         expect: {  
>             statusCode: 200,  
>             body:{  
>                 id: 1,  
>                 name: "codelint",  
>                 email: "codelint@foxmail.com"  
>             },  
>             headers:{  
>                 "content-type": "application/json; charset=utf-8"  
>             }  
>         },  
>         setup: function(next, title, cs) {  
>             console.log("[i-setup]: function defined in context".grey);  
>             next();  
>         },  
>             teardown: function(next, title, cs) {  
>             console.log("[i-teardown]: function defined in context".grey);  
>             next();  
>         },  
>         before: function(next, title, cs) {  
>             console.log("[i-before]: function defined in context".grey);  
>             next();  
>         },  
>         after: function(next, title, cs) {  
>             console.log("[i-after]: function defined in context".grey);  
>             next();  
>         }  
>     },  
>     "测试用例2: 测试POST API": {  
>         input: {  
>             method: "POST",  
>             path:"/api/for/test/post",  
>             headers: {  
>                 "content-type": "application/json; charset=utf-8"  
>             },  
>             body:{  
>                 abc: 1,  
>                 str: "str"  
>             }  
>         },  
>         expect: {  
>             statusCode: 200,  
>             body:{  
>                 abc: 1,  
>                 str: "str"  
>             },  
>             headers:{  
>             }  
>         },  
>         errorMessage: "api for test get"  
>     },  
>     "异常情况：该请求timeout": {  
>         input: {  
>             method: "GET",  
>             path: "/api/for/test/timeout"  
>         },  
>         expect: {  
>         }  
>     }  
> };  
`
4. 运行
> \# 运行测试  
> testful -d $DIR -f $DIR/server.context.json

5. testful帮助(testful –help)
> Usage:  
>    testful [options] case_files  
>    testful [options] -d ./cases/in/the/path -f ./server.context.js  
>    
> Options:  
>   --suffix, -s   the cases file's suffix, it will work when '--basedir' specified                   [default: "case.js"]  
>   --colors, -m   colors mode (broswer or conosle)                                                   [default: "console"]  
>   --basedir, -d  the cases files parent's directory  
>   --custom, -c   remove all default after match & assert  
>   --config, -f   server configuration file(js/json), if give json ,then will test a server not start by the tester.  
>   --host, -h     host to testing, if exist config option, will overwrite the host field of the file(default:
>                  'localhost')  
>   --port, -p     port to testing, will overwrite option 'config' setting (default: 5555)  
>   --timeout, -t  set timeout to the request, will overwrite option 'config' setting (default: 500)  
>   --help, -H     print help info  
>   --verbose, -v  verbose output  
 
参考：
* [使用testful进行restful api测试](http://inotseeyou.com/2014/10/23/%E4%BD%BF%E7%94%A8testful%E6%B5%8B%E8%AF%95http-api%E6%9C%8D%E5%8A%A1/)
* [testful介绍：http://inotseeyou.com/?p=195](http://inotseeyou.com/?p=195)
* [github地址：https://github.com/codelint/testful](https://github.com/codelint/testful)
* [RESTful百度百科：http://baike.baidu.com/view/5798116.htm?fr=aladdin](http://baike.baidu.com/view/5798116.htm?fr=aladdin)
* [AJAX百度百科：http://baike.baidu.com/subview/1641/5762264.htm?fr=aladdin](http://baike.baidu.com/subview/1641/5762264.htm?fr=aladdin)