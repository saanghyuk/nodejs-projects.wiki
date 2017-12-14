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

app.listen(3000, ()=>{
    console.log('Server is running on port 3000...');
});

</pre>
아직 라우터는 설정하지 않았지만, 이게 기본 셋팅임. 
<Blockquote>bodyParser.urlencoded true vs false 이 부분은 다시 찾아보자. </Blockquote>