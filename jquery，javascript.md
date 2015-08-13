javascript：
     <scirpt type='text/javascript'>
         alter('welcome to now.')
         var age = 19;   ----------变量定义

         function foo(arg){
                alter(arg);
         }

         foo('welcome');
         var tmp = foo('welcome')
         console.log(tmp)
     </script>

自执行函数：
  （function(){
        alter('songxiaonuo')
  })()

字符串操作：
  var str = "songxiaonuo"
  console.log(str.length);
  console.log(str.chatAt(0));
  console.log(str.substring(0,2));
  console.log(str.substring(1,5))

数组：
  var  array = [1,2,3,5,6,76,8];
  console.log(array);
  console.log(array[0]);
  console.log(array[array.length-1]);
添加
array.push(66);
console.log(array);

array.unshift(543)
console.log(array)

array.splice(1,0,9898); 在第一个位置放入9898
console.log(array)

删除
pop,shift,splice(inedx,count):从第几个位置取几个数量。

a = [23,45,67]
b =  [23,54,22]
a.concat(b)
a.reverse()

a.join('_')---------字符串化

a.lenght：字符串长度。


a.lenght：字符串长度。
 

<script type='text/javascript'>
字典：
  var dian = {'k2':21,'k4':54}
  var liss = [23,45,32,34,76]
遍历
  for (var item in liss){
    console.log(liss[item]);
}

for (var i=0;i<liss.length;i++){
  console.log(liss[i]);
}

for(var item in dian){
  console.log(dian[item]);
}

jquery方式：
  $.each(dian,function(k,v){
    
})
</script>

DOM编程：
<h1 onclick='foo();'>请点击</h1> -----------点击的时候会执行对应的函数
  <script type='text/javascript'>
    function foo(){
      var result = confirm('welcome to now')
     if(result){
        console.log("zouba!!!!");
        window.location.href = 'http://www.baidu.com'
      }else{
          console.log("xiexieni!!");
  }
    console.log（result）;  --------true/false;
}
  </script>

定时器：
<h1 onclick='start();'>start</h1>
<h1 onclick='stop();'>stop</h1>
  <script type='text/javascript'>
    function executes(){
      console.log('google')
    }
  var occ = null
  function start(){
  occ = setInterval('executes()',2000);
  //occ = setTimeout('executes()',2000);
}

  function stop(){
  clearInterval(occ);
  //clearTimeout(occ);
  }
  </script>

跑马灯：
<title>你好，你访问的地址超时了！！&nbsp;&nbsp;</title>
<script type="text/javascript">
  fucntion go(){
    var content = document.title;
    var firstChar = content.charAt(O)
    var sub = content.substring(1,content,lenght)
    document.title = sub + firstChar;
}

setInterval('go()',1000);


-------------------+++-------------------==========--------------
DOM编程：
  cc = document.getElementById('2')
  cc.className='c32'  ----将id是2 的class更改为c32.
  $('#2').attr('class','c32')


<div id='cc' style='font-size:50px;'>song</div>
<input type='button' onclick='change();' value='try once' />
<script type='text/javascript'>
    funciton change(){
        var occ = document.getElementById('cc');
        occ.innerText('xiaonup')
        alter(occ.innerHtml)
}

伪造提交标签：
<body style='margin:0px;'>
  <form id='form' action='http://www.baidu.com'>
    <input type='text' />
    <input type='button' onclick='sm();' value='try once' />
  </form>

<script type='text/javascript'>
  function sm(){
      document.getElementById('form').submit()
  }
</script>
</body>

模态对话框的方法。。
<div>删除
<input type='button' onclick='sm();' value='提交' />
</div>
<input type='button' value='取消' />
<div>添加</div>
<div>修改</div>