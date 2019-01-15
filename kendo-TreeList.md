```
<%@ page language="java" contentType="text/html;charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<%@ page session="true" %>
<html>
<head>
<link rel="stylesheet" href="/resources/js/kendoui/styles/kendo.common.min.css" />
<link rel="stylesheet" href="/resources/js/kendoui/styles/kendo.default.min.css" />
<link rel="stylesheet" href="/resources/js/kendoui/styles/kendo.default.mobile.min.css" />

<script type="text/javascript" src="/resources/js/jquery-3.3.1.min.js"></script>
<script type="text/javascript" src="/resources/js/kendoui/js/kendo.all.min.js"></script>
<script type="text/javascript" src="resources/js/kendoui/js/cultures/kendo.culture.ko-KR.min.js"></script>

<div id="example">

        <div id="treelist"></div>


        <script>
            $(document).ready(function() {
                var data = [
                	{"EmployeeId":1, "FirstName":"Dary1", "ReportsTo":null, "useYn": "Y", "onlyReadYn": "Y" },
                	{"EmployeeId":2, "FirstName":"Dary2", "ReportsTo":1, "useYn": "Y", "onlyReadYn": "Y"  },
                	{"EmployeeId":3, "FirstName":"Dary3", "ReportsTo":1, "useYn": "N", "onlyReadYn": "Y"  },
                	{"EmployeeId":4, "FirstName":"Dary4", "ReportsTo":2, "useYn": "Y", "onlyReadYn": "Y"  },
                	{"EmployeeId":5, "FirstName":"Dary5", "ReportsTo":3, "useYn": "N", "onlyReadYn": "Y"  },
                ];

                $("#treelist").kendoTreeList({
                    dataSource: {
                    	data: data,
                        schema: {
                            model: {
                                id: "EmployeeId",
                                parentId: "ReportsTo",
                                fields: {
                                    ReportsTo: { field: "ReportsTo",  nullable: true },
                                    EmployeeId: { field: "EmployeeId", type: "number" },
                                    FirstName: { field: "FirstName", editable: false },
                                    useYn: { field: "useYn", editable: true },
                                    onlyReadYn: { field: "onlyReadYn", editable: true },
                                },
                                expanded: true,
                            }
                        }
                    },
                    height: 540,
                    //selectable: true,
                    editable: "popup",
                    //filterable: true,
                    sortable: true,
                    change: function(e){
                    	console.log(e);
                    },
                    columns: [
                        { 
                        	command: [
                        		{name: "edit", text:"edit"},
                        	], width: '200px' 
                        },
                        { field: "FirstName", expandable: true, title: "First Name", width: 280},
                        { field: "useYn", title: "useYn", width: 160 },
                        { field: "onlyReadYn", title: "onlyReadYn", width: 160 },
                        { field: "applySub", title: "하위메뉴", hidden: true, template: '<input type="checkbox" />' },
                    ],
                    //pageable: {
                    //    pageSize: 15,
                    //    pageSizes: true
                    //}
                });
            });
        </script>

        <style>
            .employee-photo {
                display: inline-block;
                width: 32px;
                height: 32px;
                border-radius: 50%;
                background-size: 32px 35px;
                background-position: center center;
                vertical-align: middle;
                line-height: 32px;
                box-shadow: inset 0 0 1px #999, inset 0 0 10px rgba(0,0,0,.2);
                margin-left: 5px;
            }

            .employee-name {
                display: inline-block;
                vertical-align: middle;
                line-height: 32px;
                padding-left: 3px;
            }
        </style>
    </div>

```