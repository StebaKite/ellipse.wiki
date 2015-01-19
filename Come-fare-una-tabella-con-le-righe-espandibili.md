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

### Come si usa
* su ogni riga `<tr>` che ha sottodettagli inserisci una `class="parent"` e assegna un `id=ID` _(può essere l'id di tabella che lega il sottodettaglio al suo parent_
* su ciascun sottodettaglio legato inserisci una `class=child-ID` dove l'ID è quello del suo parent

