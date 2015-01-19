Se vuoi creare una pagina che elenca informazioni con la possibilità di espandere la singola riga e visualizzare sottodettagli, puoi usare questa function jquery:

`
$(function() {
	$('tr.parent')
		.css("cursor","pointer")
		.attr("title","Click per espandere/collassare")
		.click(function(){
			$(this).siblings('.child-'+this.id).toggle();
		});
	$('tr[@class^=child-]').hide().children('td');
});
 
`
Nel tuo CSS hai bisogno gli stili da applicare alla tabella espandibile, ad esempio :

`
table.detail, table.detail td, table.detail th {
	border-collapse:collapse;
	border:1px solid black;
}
table.detail tr.parent {
	font-weight:bold;
}
`




### Come si usa
* su ogni riga `<tr>` che ha sottodettagli inserisci una `class="parent"` e assegna un `id=ID` _(può essere l'id di tabella che lega il sottodettaglio al suo parent_
* su ciascun sottodettaglio legato inserisci una `class=child-ID` dove l'ID è quello del suo parent

### Esempio
<script>
$(function() {
	$('tr.parent')
		.css("cursor","pointer")
		.attr("title","Click to expand/collapse")
		.click(function(){
			$(this).siblings('.child-'+this.id).toggle();
		});
	$('tr[@class^=child-]').hide().children('td');
});
</script>

<table id="detail_table" class="detail">
	<col style="width:40px;">
	<col style="width:80px;">
	<col style="width:150px;">
	<col style="width:40px;">
<thead>
	<tr>
		<th>ID</th>
		<th colspan="2">Name</th>
		<th>Total</th>
	</tr>
</thead>
<tbody>
	<tr class="parent" id="row123">
		<td>123</td>
		<td colspan="2">Bill Gates</td>
		<td>100</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-01-02</td>
		<td>A short description</td>
		<td>15</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-02-03</td>
		<td>Another description</td>
		<td>45</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-03-04</td>
		<td>More Stuff</td>
		<td>40</td>
	</tr>

	<tr class="parent" id="row456">
		<td>456</td>
		<td colspan="2">Bill Brasky</td>
		<td>50</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-01-02</td>
		<td>A short description</td>
		<td>10</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-02-03</td>
		<td>Another description</td>
		<td>20</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-03-04</td>
		<td>More Stuff</td>
		<td>20</td>
	</tr>

	<tr class="parent" id="row789">
		<td>789</td>
		<td colspan="2">Phil Upspace</td>
		<td>75</td>
	</tr>
	<tr class="child-row789">
		<td>&nbsp;</td>
		<td>2007-01-02</td>
		<td>A short description</td>
		<td>33</td>
	</tr>
	<tr class="child-row789">
		<td>&nbsp;</td>
		<td>2007-02-03</td>
		<td>Another description</td>
		<td>22</td>
	</tr>
	<tr class="child-row789">
		<td>&nbsp;</td>
		<td>2007-03-04</td>
		<td>More Stuff</td>
		<td>20</td>
	</tr>
</tbody>
</table>