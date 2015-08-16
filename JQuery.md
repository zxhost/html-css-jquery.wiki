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

  