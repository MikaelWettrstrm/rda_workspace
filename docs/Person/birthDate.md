# Födelsedatum

<table>
<tr><td>shapeID</td><td>Person</td></tr>
<tr><td>propertyID</td><td>birthDate</td></tr>
<tr><td>propertyLabel</td><td>Födelsedatum</td></tr>
<tr><td>definition</td><td>Tid för personens födelse</td></tr>
<tr><td>mandatory</td><td>TRUE</td></tr>
<tr><td>repeatable</td><td>FALSE</td></tr>
<tr><td>valueNodeType</td><td>Literal</td></tr>
<tr><td>valueDataType</td><td>xsd:date</td></tr>
<tr><td>KBV IRI</td><td>https://id.kb.se/vocab/birthDate</td></tr>
<tr><td>RDA</td><td>date of birth</td></tr>
<tr><td>RDA IRI</td><td>http://rdaregistry.info/Elements/a/P50121</td></tr>
<tr><td>mapping</td><td>exactMatch</td></tr>
<tr><td>status</td><td>active</td></tr>
<tr><td>severity</td><td>warning</td></tr>
<tr><td>message</td><td>"Obligatoriskt. Ange om det går att fastställa."@sv; Födelsetid bör anges som årtal eller fullständigt datum."@sv .</td></tr>
<tr><td>marc21</td><td>100 $d, 046 $f</td></tr>
<tr><td>marc21Note</td><td>100 $d i bib  </td></tr>
<tr><td>modellingNote</td><td>Ta bort egenskapen lifeSpan</td></tr>
<tr><td>normalizationNote</td><td>https://api.triplydb.com/s/nFumw0bqk</td></tr>
<tr><td>comment</td><td>Två olika valideringar: varning om uppgiften saknas och "violation" om datum inte följer standard. Antingen födelse- eller dödstid ska anges, varning om inget av dem finns. Anges enligt EDTF som omvandlas till en sträng som förstås av människor…</td></tr>
</table>
