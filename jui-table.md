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
jui.ready([ "grid.table" ], function(table) {
    table_1 = table("#table_1", {
        data: [
            { name: "Hong", age: "20", location: "Ilsan" },
            { name: "Jung", age: "30", location: "Seoul" },
            { name: "Park", age: "15", location: "Yeosu" },
            { name: "Kang", age: "32", location: "Seoul" },
            { name: "Song", age: "12", location: "Gwangju" },
            { name: "Yoon", age: "22", location: "Damyang" },
            { name: "Kim", age: "33", location: "Busan" },
            { name: "Hwang", age: "21", location: "Seoul" }
        ]
    });
});
</script>
</head>
<body class="jui">
<table id="table_1" class="table simple">
    <thead>
    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Location</th>
    </tr>
    </thead>
    <tbody></tbody>
</table>

<script data-jui="#table_1" data-tpl="row" type="text/template">
    <tr>
        <td><!= name !></td>
        <td><!= age !></td>
        <td><!= location !></td>
    </tr>
</script>

</body>
</html>
```