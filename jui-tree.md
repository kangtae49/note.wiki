```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
<link rel="stylesheet" href="/resources/js/jui/ui.min.css" />
<link rel="stylesheet" href="/resources/js/jui/ui-jennifer.min.css" />
<link rel="stylesheet" href="/resources/js/jui/grid.min.css" />
<link rel="stylesheet" href="/resources/js/jui/grid-jennifer.min.css" />
<script type="text/javascript" src="/resources/js/jquery-1.8.0.min.js" ></script>
<script type="text/javascript" src="/resources/js/jui/core.min.js" ></script>
<script type="text/javascript" src="/resources/js/jui/ui.min.js" ></script>
<script type="text/javascript" src="/resources/js/jui/grid.min.js" ></script>
<script>
jui.ready([ "ui.tree" ], function(tree) {
    tree = tree("#tree", {
        root: { title: "root1" },
        event: {
            select: function(node) {
                this.select(node.index);
                alert("index(" + node.index + "), title(" + node.data.title + ")");
            }
        },

    });
    
    tree.append({title: "abc"})
    tree.append("0", {title: "xxd", cnt: 0, totalCnt:10})
});
</script>
<script data-jui="#tree" data-tpl="node" type="text/template">
<li>
    <div><i></i> 
	<!= title !>
    	<! if (node.data.hasOwnProperty('cnt')) { !>
	        (<!= cnt !>/<!= totalCnt !>)
	<! } !> 
    </div>
    <ul></ul>
</li>
</script>
</head>
<body class="jui">

	<ul id="tree" class="tree line-file"></ul>

</body>
</html>
```