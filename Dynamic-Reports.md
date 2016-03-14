When you are trying to create report for a particular employee using his employee id then the query has to have that id as one of the conditions in your SQL. You can get this id value from session or parameter. To be able to create such reports  you can use the dynamic query feature in Caxpy.

Watch the below video to see how it can be done.

<a title="How to create dynamic queries using caxpy" href="https://dl-web.dropbox.com/get/Public/dynamicquery.swf?_subject_uid=55897148&amp;w=AABjR1lptDK2y9qo9P8InLozvb2Xgdsa4idIXf3R3gx7mQ" target="_blank">How to create dynamic queries</a>

A sample query would look like

<code>
select product_family,product_category,sum(store_sales) as store_sales,sum(store_cost) as store_cost from agg_g_ms_pcat_sales_fact_1997 where product_family=<span style="color: red;">'&lt;family&gt;'</span> group by product_family,product_category
<code></code></code>

&nbsp;

You can see how the parameter has been put in the query using brackets. &lt;family&gt;

<a href="http://caxpy.com/blog/wp-content/uploads/2015/01/2015-01-05_1503.png">
</a> <a href="http://caxpy.com/blog/wp-content/uploads/2015/01/2015-01-31_0514.png"><img class="aligncenter size-full wp-image-100" src="http://caxpy.com/blog/wp-content/uploads/2015/01/2015-01-31_0514.png" alt="2015-01-31_0514" /></a>

&nbsp;

The embed code generated for the above report would look like

<code>&lt;div class='caxpy-report' id="1422660242953" data-params=<span style="color: red;">[{"name":"family","value":"Drink"}]'</span> &gt;&lt;/div&gt;</code>

If you are trying to embed this in a jsp file then you can provide parameters from your request attribute as show below.

<code>&lt;div class='caxpy-report' id="1422660242953" data-params=<span style="color: red;">'[{"name":"family","value":"&lt;%=request.getParameter("family")%&gt;"}]'</span> &gt;&lt;/div&gt;</code>

&nbsp;

Important notes:
<ul>
	<li>Provide single quotes for string parameters ex: <em>select id,name from footable where name='&lt;name&gt;'</em></li>
	<li>Parameter names are case sensitive. If you have provided <em>&lt;Family&gt;</em> in query then when adding parameter you must provide the name as <em>Family</em></li>
</ul>