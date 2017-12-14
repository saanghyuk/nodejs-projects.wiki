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


<h3>Serve html pages</h3>

frame work없이, node.js그 자체로 만든 웹서버. 
어려운것 같지만, 한줄씩 따라가면 별거 없음.


<pre>

const http = require('http'); //http module import
const url=require('url'); //url을 parse해줌. hostname, port등을 갈라줌. 
const path = require('path');
const fs = require('fs');

const mimeTypes = {
    "html": "text/html",
    "jpeg": "image/jpeg",
    "jpg": "image/jpg",
    "png": "image/png",
    "js": "text/javascript",
    "css": "text/css"
};

http.createServer((req, res)=>{
   var uri= url.parse(req.url).pathname;
   var fileName = path.join(process.cwd(), uri);
   console.log(`Loading ${uri}`);
   var stats;

   try{
       stats = fs.lstatSync(fileName);
   } catch(e){
        res.writeHead(404, {'Content-type': 'text/plain'});
        res.write('404 Not Found\n');
        res.end();
        return;
   }

   if(stats.isFile()){
       var mimeType = mimeTypes[path.extname(fileName).split(".").reverse()[0]];
       res.writeHead(200, {'Content-type': mimeType});

        var fileStream = fs.createReadStream(fileName);
        fileStream.pipe(res);

   }else if(stats.isDirectory()){
       res.writeHead(302, {
           'Location': 'index.html'
       });
       res.end();
   }else{
       res.writeHead(500, {
           'Content-type': 'text/plain'
       });
        res.write('500 Interval Error \n');
        res.end();
   }

}).listen(1337);
</pre>

참고로 lstat은, file에 대한 정보를 받음.
위 로직을 보면, 파일에 대한 정보를 받으면, try ok, 없으면 바로 404보내고 끝. 
그리고, createReadStream에서 파일을 읽어서, 
fileStream.pipe로, 파일을 내보냄. 
 
<a href="http://mudchobo.tistory.com/542">http://mudchobo.tistory.com/542</a>