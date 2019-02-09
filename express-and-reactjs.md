Express安装：

1.手动安装：
```
mkdir workspace
cd workspace
npm init
#注意npm init执行到entry point (index.js)，在entry point (index.js)后添加app.js
npm install express --save
npm install multer --save
npm install body-parser --save
npm install cookie-parser --save
```
2.使用生成器安装：
```
npm install express-generator -g
express --view=pug myapp
cd myapp
npm install
set DEBUG=myapp:* & npm start  #Windows安装命令
#DEBUG=myapp:* npm start       #MAC and Linux安装命令
```
代码：
app.js基础框架：

```
//使用express必须的引用
var express = require("exprss");
var app = express();

//node.js 中间件，用于处理 enctype="multipart/form-data"（设置表单的MIME编码）的表单数据。
var multer = require("multer");

// node.js 中间件，用于处理 JSON, Raw, Text 和 URL 编码的数据。
var bodyparser = require("body-parser");

//node.js中间件，用于处理文件
var fs = require("fs");

//需要使用的json,image,html的存放处;一般文件名设置为public
app.use(express.static(__dirname + "public"));

//设置编码格式
app.use(bodyParser.urlencoded({ extended: false }));
//route;为不同的访问路径，指定不同的处理方法。
app.get("/",function(req,res){
res.send("hello world");
})

//设置服务的端口
var server = app.listen(3000,function(){
var host = server.address().address
var port = server.address().port

Console.log("访问地址为 http://%s:%s", host, port)
})
```

Reactjs在线调用库：
```
<script src="https://cdn.staticfile.org/react/16.4.0/umd/react.development.js"></script> 
<script src="https://cdn.staticfile.org/react-dom/16.4.0/umd/react-dom.development.js"></script> 
<script src="https://cdn.staticfile.org/babel-standalone/6.26.0/babel.min.js"></script>

或者

<script src="https://unpkg.com/react@16/umd/react.development.js"></script> 
<script src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/babel-standalone@6.15.0/babel.min.js"></script>
```

代码：
React基础框架：
```
function Clock(props) {
   return ( 
      <div> 
         <h1>Hello, world!</h1> 
         <h2>现在是 {props.date.toLocaleTimeString()}.</h2>
    </div>
    ); 
}

ReactDOM.render( 
    <Clock date={new Date()} />,
    document.getElementById('example')
 );


或者

class Clock extends React.Component{
   Render(){
      Return(
        <div> 
            <h1>Hello, world!</h1> 
            <h2>现在是 {props.date.toLocaleTimeString()}.</h2>
        </div> 
      ); 
   }
}
ReactDOM.render( 
    <Clock date={new Date()} />,
    document.getElementById('example')
 );

```
