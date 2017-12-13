<h3>Basic Http</h3>
<a href="https://nodejs.org/en/about/">https://nodejs.org/en/about/</a>

<pre>
const http = require('http'); //http module import

const hostname = '127.0.0.1'; //localhost
const port = 3000; //port

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World\n');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
  //letting the user know the server is running 

});
</pre>

그리고, pakcage.json을 갖게 하기 위해서. 
<Blockquote>npm init</Blockquote>


위 상태로 실행 시켜보면, 
<Blockquote>
node index.js
</Blockquote>


