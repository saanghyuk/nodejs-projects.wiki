<h3>Dependencies</h3>
<h4>body-parser -> parsing data</h4>
<Blockquote>
It parses the HTTP request body. This is usually necessary when you need to know more than just the URL you hit, particular in the context of a POST or PUT PATCH HTTP request where the information you want is contains in the body.

Basically its a middleware for parsing JSON, plain text, or just returning a raw Buffer object for you to deal with as you require.
</Blockquote>

<h4>jade -> templating engine</h4>
<Blockquote>
It allows us to use html with node.js
</Blockquote>

<h4>nodemailer</h4>

<h3>App.js</h3>

<pre>
var express = require('express');
var path = require('path');
var bodyParser= require('body-parser');
var nodemailer = require('nodemailer');


var app =express();
app.use(bodyParser.json()); //middleware setup to parse setup
app.use(bodyParser.urlencoded({extended: false}));

app.get('/', (req, res)=>{
   res.send('Hello, World')
});


app.listen(3000, ()=>{
    console.log('Server is running on port 3000...');
});

</pre>

그런데 여기서 중요한건, 
res.send('<테그>Hello, World</테그>')
이런식으로 보낼 수 있음. 
그런데 이렇게, function안에다가 넣을 수 없잖아. 
그러니깐 template engine을 쓰는 것. 
여기서는 jade를 쓴다. 


<Blockquote>
bodyParser.urlencoded true vs false 이 부분은 다시 찾아보자.
 </Blockquote>


<h3>Page Routes / Views </h3>

<pre>
app.set('views', path.join(__dirname, 'views')); //views will be in views directory
app.set('view engine', 'jade'); //I will use jade for my templating engine

app.use(bodyParser.json()); //middleware setup to parse setup
app.use(bodyParser.urlencoded({extended: false}));

app.get('/', (req, res)=>{
   res.render('index');
});
</pre>

<h5>views/index.jade</h5>
<pre>
h3 Hello World
</pre>

jade는 기본적으로 테그 대신, indent로 작동함. 
<a href="https://naltatis.github.io/jade-syntax-docs/">jade document</a>
같은 레벨에 있으면, 같은 들여쓰기. 
내부에 있으면, 들여쓰기를 해야함. 
들여쓰기든, 띄어쓰기든 상관 없지만, 같은 수준이면 consistent 해야함. 

그럼 이제, nav같은거는 어떻게?
모든 views마다 만들 수 없잖아.
그걸 할 수 있음.
<h5>layout.jade</h5>
<pre>
doctype html
html
    head
        title my jade template
    body
        h1 Hello World
</pre>

이제 index에서도 이 layout을 쓰고 싶잖아. how?
index.jade의 맨 위에다가
<pre>
extends layout

block content
    h3 Hello World
</pre>


http://getbootstrap.com/docs/4.0/examples/jumbotron/
여기 있는 템플릿을 써보자. 
이 템플릿코드를 복사해서, 
jade로 converting 하면 됨. 
There is jade converter we can use. 
참고로 bootstrap을 쓸때도, 
다운로드 해서 쓸꺼면, 미들웨어로 public folder 사용한다고 명시해야함. 
<pre>
app.use(express.static(path.join(__dirname, 'public')));
</pre>
public folder를 static한 친구들을 위해 쓰겠다는 것.
그 다음에 html에서
<pre>
    <link href="/stylesheets/bootstrap.min.css" rel="stylesheet">
</pre>
이렇게 하면, express가 알아서 public 안에 있는 css folder를 찾아감. 


<h5>jade-converter</h5>
<a href="http://html2jade.org/">http://html2jade.org/</a>
여기서 컨버팅 한 후에, 
layout.jade에 붙여 넣는다.


그리고, 라우터에서 변수 던질 수도 있음.
<h5>app.js</h5>
<pre>
app.get('/', (req, res)=>{
   res.render('index', {title: 'Welcome'});
});
</pre> 

<h5>index.jade</h5>
<pre>

block content
    .jumbotron
        .container
            h1.display-3 #{title}
            p
</pre> 
#하고, 던진 변수명 쓰면 됨. 

또한, jade에서 서로 템플릿 가져다 쓸 수 있음. 
ex)
<pre>
extends layout

block content
    .jumbotron
</pre>
layout이라는 template file을 가지고 와서,
block content밑에 있는 .jumbtron을 block content로 지정해 놓음. 
그 다음에 layout에 가서 실제로 그 block content를 쓸 곳에다가 지정 하면 됨
how?
<pre>
              li.nav-item
                        a.nav-link.disabled(href='/contact') contact
        main(role='main')
                block content
                hr
</pre>
이렇게

