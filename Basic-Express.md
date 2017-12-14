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