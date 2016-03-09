```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title></title>
</head>
<body>
    <ul id="tab">
        <li data-tab="zl">申请专利</li>
        <li data-tab="zj">中间文件</li>
    </ul>
<script>
window.onload = function(){
    var tab = document.getElementById('tab');
    tab.onclick = function(e){
        e = e || event;
        var target = e.target||e.scrElement;
        var data = target.getAttribute('data-tab');
        var iframe = document.createElement('iframe');
        if(data === "zl"){
            iframe.src = "zl.jsp"
        }else if(data === "zj"){
            iframe.src = "zj.jsp"
        }
    }
}
</script>    
</body>
</html>
```