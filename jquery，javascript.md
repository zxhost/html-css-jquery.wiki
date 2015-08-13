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





