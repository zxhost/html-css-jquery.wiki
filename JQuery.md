请看jquery的手册，全面。。
<script src='jquery.xxx.js'></script>
$("#d2").text();   ----------取text,
$("#d2").text('welcome now'); --------修改text

选择器：
  <script type="text/javascript" src="jquery.2.xxx.js">
  <script type="text/javascript">
      $(function(){
           #alert('songxiaonuo');       ---------------页面加载就执行了。
           #$("#id2").text('i lover');    -------------修改id为id2的文本内容，
           $("p").text(); --------------------取出标签为p的内容数据。
           $('.class2').text(hidee)
           $('#id2','.class2',div,p).text('修改的内容')
           $('div p').text('songxiaonuode') ------div 容器中的p标签修改其内容。
})
</script>

属性：
  $("input[cc='2']").val('xingdong')
  $("input[cc='2']").val()

筛选：
  $('id2').children().val('child')
<div id='id2'>
  <input id='song' type='text' sun='3' />
</div>

$('#song').parent().addClass('c2');  ----添加一种样式。
注意：parent表示所有的祖先。

属性：
  <div auto='nuo' class='y'>  
    <span id='song'></span>
  </div>
 $('#song').parent().attr('auto','xiao')
  ---改变div的属性为xiao

回到顶点
  $('body').scrollTop()  ---位置点
  $('body').scroolTop(0)

绑定事件
<div class='gotop hide'>返回顶部</div>
  $(function(){
     $('.gotop').click(function(){   -----class 为gotop的绑定单击事件
          $('body').scrollTop(0)
  });
      $(window).scroll(function(){
          var top = $('body').scrollTop();
          if (top>10){
               $('.gotop').removeClass('hide');
          }else{
               $('.gotop').addClass('hide');
}
})
})  

事件函数：
    搜索：<input id='search' type='text' value='please input ....'>


  


