在node中BOM 、 DOM
浏览器中没有读写文件的权利 但node有
### 读取文件
fs是file-system的简写，就是文件系统的意思<br>
在fs这个核心模块中，提供了所有文件相关的额API<br>
例如 fs.readFile 就是用来读文件<br>
### 最简单的http服务
<pre>
var http = require('http')
//1.创建 Service
var service = http.createServer()
//2.监听request请求事件，设置请求处理函数
service.on('request', function(req, res) {
  console.log('收到请求，请求路径是' + req.url)
  // res.write('hello')
  // res.write('world')
  // res.end()
  //上面的方式比较麻烦 推荐使用更简单的方式 直接end的同时发送相应数据
  // res.end('hello world')
  //根据不同的请求路径发送不同的响应结果
  //1.获取请求路径
  //  req.url获取到的是端口号之后的那一部分路径 也就是说所有的url都是以/开头的
  //2.判断路径处理响应
  // 相应内容只能是二进制数据或者字符串  数字对象数组等不行
  var url = req.url
  var projec = [
    {
      name: '1',
      id: '1'
    },
    {
      name: '1',
      id: '1'
    },
    {
      name: '1',
      id: '1'
    },
    {
      name: '1',
      id: '1'
    }
  ]
  if (url == '/') {
    res.end(req.url)
  } else if (url == '/login') {
    res.end(JSON.stringify(projec))
  } else {
    res.end('404 not Found')
  }
})
//3.绑定端口号，启动服务
service.listen(3000, function() {
  console.log('服务器启动，可以访问了~')
})

</pre>

**EcmaScript**<br />
  **没有DOM BOM**<br />
**核心模块**<br />
**第三方模块**<br />
**用户自定义模块**<br />


**核心模块**
Node为JS提供了很多服务器级别的API，这些API绝大多数都被包装到了一个具名的核心模块中了
例如文件操作的fs核心模块 http服务构建的http模块 path路径操作模块 os操作系统的信息模块
require 加载具名模块

**加载与导出**
require方法的作用<br />
1.加载文件模块并执行<br />
2.拿到被加载文件模块到处的接口对象<br />
在每个文件模块中都提供了一个对象:exports<br />
exports默认是一个空对象<br />
要做到就是把所有需要被外部访问的成员引进来<br />
<pre>
var foo = 'bbb'
exports.foo = 'hello'

exports.add = function(x,y){
  return x+y
}
</pre>
**端口号**
所有联网的程序都需要进行网络通信<br />
计算机中只有一个物理网卡，而且同一个局域网中，网卡的地址必须是唯一的<br />
网卡是通过唯一的ip地址进行定位的<br />
www.baidu.com<br />
DNS转化为ip地址定位、端口号定位的响应的应用程序(浏览器会帮你开端口号)<br />
端口号的范围从0-65536之间<br />
**Cotent-Type**
<pre>
var http = require('http')

var service = http.createServer()

service.on('request',function(req,res){
  console.log('请求我的:'+ req.socket.remotePort)
  //在服务器默认发送的数据是utf-8编码的内容
  //但是浏览器不知道你是utf-8编码的内容
  //浏览器在不知道服务器相应内容的编码的情况下会按照当前操作系统的默认编码去解析
  //中文操作系统默认是gbk编码 所以会乱码，所以需要服务器告诉发送的内容是什么编码

  //Content-Type告诉对方发送的数据内容是什么类型
  

  var url = req.url
  if(url == '/plain'){
    res.setHeader('Content-Type','text/plain;charset=utf-8')
    res.end('hello 世界')
  }else if(url == '/html'){
    res.setHeader('Content-Type','text/html;charset=utf-8')
    res.end('<p>hello</p>')
  }

})

service.listen(3000,function(){
  console.log('访问 http://127.0.0.1:3000/')
})
</pre>
图片不需要指定编码，一般只为字符数据指定编码 去掉utf-8
学会结合fs发送文件中的数据
