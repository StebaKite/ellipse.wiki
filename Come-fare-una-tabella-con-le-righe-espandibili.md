Se vuoi creare una pagina che elenca informazioni con la possibilità di espandere la singola riga e visualizzare sottodettagli, puoi usare questa function jquery:

`$(function() {
	$('tr.parent')
		.css("cursor","pointer")
		.attr("title","Click per espandere/collassare")
		.click(function(){
			$(this).siblings('.child-'+this.id).toggle();
		});
	$('tr[@class^=child-]').hide().children('td');
});`

Nel tuo CSS hai bisogno gli stili da applicare alla tabella espandibile, ad esempio :

`table.detail, table.detail td, table.detail th {
	border-collapse:collapse;
	border:1px solid black;
}
table.detail tr.parent {
	font-weight:bold;
}`




### Come si usa
* su ogni riga `<tr>` che ha sottodettagli inserisci una `class="parent"` e assegna un `id=ID` _(può essere l'id di tabella che lega il sottodettaglio al suo parent_
* su ciascun sottodettaglio legato inserisci una `class=child-ID` dove l'ID è quello del suo parent

### Esempio di tabella coi dettagli espansi

<table id="detail_table" class="detail">
	<col style="width:40px;">
	<col style="width:80px;">
	<col style="width:150px;">
	<col style="width:40px;">
<thead>
	<tr>
		<th>ID</th>
		<th colspan="2">Descrizione</th>
		<th>Totale</th>
	</tr>
</thead>
<tbody>
	<tr class="parent" id="row123">
		<td>123</td>
		<td colspan="2">Preventivo principale</td>
		<td>12500</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-01-02</td>
		<td>Primo sottopreventivo</td>
		<td>1500</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-02-03</td>
		<td>Secondo sottopreventivo</td>
		<td>4500</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-03-04</td>
		<td>Terzo sottopreventivo</td>
		<td>6000</td>
	</tr>

	<tr class="parent" id="row456">
		<td>456</td>
		<td colspan="2">Altro preventivo principale</td>
		<td>3500</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-01-02</td>
		<td>Primo sottopreventivo</td>
		<td>500</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-02-03</td>
		<td>Secondo sottopreventivo</td>
		<td>1000</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-03-04</td>
		<td>Terzo sottopreventivo</td>
		<td>2000</td>
	</tr>
</tbody>
</table>

### HTML

`<table id="detail_table" class="detail">
	<col style="width:40px;">
	<col style="width:80px;">
	<col style="width:150px;">
	<col style="width:40px;">
<thead>
	<tr>
		<th>ID</th>
		<th colspan="2">Descrizione</th>
		<th>Totale</th>
	</tr>
</thead>
<tbody>
	<tr class="parent" id="row123">
		<td>123</td>
		<td colspan="2">Preventivo principale</td>
		<td>12500</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-01-02</td>
		<td>Primo sottopreventivo</td>
		<td>1500</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-02-03</td>
		<td>Secondo sottopreventivo</td>
		<td>4500</td>
	</tr>
	<tr class="child-row123">
		<td>&nbsp;</td>
		<td>2007-03-04</td>
		<td>Terzo sottopreventivo</td>
		<td>6000</td>
	</tr>
	<tr class="parent" id="row456">
		<td>456</td>
		<td colspan="2">Altro preventivo principale</td>
		<td>3500</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-01-02</td>
		<td>Primo sottopreventivo</td>
		<td>500</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-02-03</td>
		<td>Secondo sottopreventivo</td>
		<td>1000</td>
	</tr>
	<tr class="child-row456">
		<td>&nbsp;</td>
		<td>2007-03-04</td>
		<td>Terzo sottopreventivo</td>
		<td>2000</td>
	</tr>
</tbody>
</table>`