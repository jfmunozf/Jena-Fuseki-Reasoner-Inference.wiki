<p>En este post vamos a configurar Apache Jena Fuseki 2.4.1 para realizar inferencia en SPARQL 1.1 basada en:</p>


<ol>
 <li>Inferencia con reglas de razonamiento de Jena Rules.</li>
 <li>Inferencia con RDFS Entailment Regimes.</li>
 <li>Inferencia con OWL.</li>
</ol>



<p>Links de interés:</p>

<ul>
  <li>[1] <a href="https://www.w3.org/TR/sparql11-entailment/" target="_blank">SPARQL 1.1 Entailment Regimes</a></li>
  <li>[2] <a href="https://jena.apache.org/documentation/assembler/assembler-howto.html" target="_blank">Jena Assembler howto</a></li>
  <li>[3] <a href="https://www.w3.org/2007/OWL/wiki/Primer" targer="_blank">PRIMER. OWL 2 Web Ontology Language</a></li>
  <li>[4] <a href="https://jena.apache.org/documentation/fuseki2/fuseki-configuration.html" target="_blank">Fuseki: Configuring Fuseki</a></li>
  <li>[5] <a href="http://tutorial-academy.com/jena-reasoning-with-rules/" target="_blank">Jena reasoning with rules</a></li>
  <li>[6] <a href="http://nacho.larrateguy.com.ar/2007/11/27/configurar-joseki-para-inferencia-en-un-modelo-owl-reglas/" target="_blank">Configurar Joseki para inferencia en un modelo OWL + Reglas</a></li>
  <li>[7] <a href="http://www.easyrdf.org/converter" target="_blank">EasyRDF Converter</a></li>
  <li>[8] <a href="https://jena.apache.org/documentation/inference/" target="_blank">Reasoners and rule engines: Jena inference support</a></li>
  <li>[9] <a href="https://www.w3.org/TR/sparql11-entailment/#OWLRDFBSEntailments" target="_blank">Entailments under the OWL 2 RDF-Based Semantics</a></li>
</ul>

<p>Ontología:</p>

<p>Tenemos los siguientes archivos correspondientes a la ontología con la que vamos a razonar/inferir conocimiento utilizando las consultas SPARQL 1.1. Utilizamos dos archivos: uno para el modelo de datos (modelo.ttl) y otro para las instancias del modelo de datos (datos.ttl):</p>

<p>modelo.ttl</p>
<pre>
    @prefix ns: <http://www.example.org/ns#> .
    @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix owl: <http://www.w3.org/2002/07/owl#> .
    @prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .

    ns:Persona      rdf:type        owl:Class .
    ns:Persona      owl:unionOf	    (ns:Hombre ns:Mujer) .
    ns:Hombre       rdf:type	    owl:Class .
    ns:Mujer	    rdf:type	    owl:Class .
    ns:conoceA	    rdf:type	    owl:SymmetricProperty .
    ns:conoceA	    rdfs:domain	    ns:Persona .
    ns:conoceA	    rdfs:range	    ns:Persona .
    ns:Caballo	    rdf:type	    owl:Class .
</pre>

<p>datos.ttl</p>

<pre>
@prefix ns: <http://www.example.org/ns#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

ns:Sancho	rdf:type	ns:Hombre .
ns:Don_Quijote	rdf:type	ns:Hombre .
ns:Don_Quijote	ns:conoceA	ns:Sancho .
ns:Rocinante	rdf:type	ns:Caballo .
ns:Dulcinea	rdf:type	ns:Mujer .
</pre>

<p>Vamos a definir el siguiente archivo de reglas de razonamiento reglas.rules</p>

<p>reglas.rules</p>

<pre>
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix ns: <http://www.example.org/ns#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

[reglaConoceA: (ns:conoceA rdf:type owl:SymmetricProperty) (?s ns:conoceA ?o) -> (?o ns:conoceA ?s)]
</pre>

<p>El anterior archivo de reglas define una regla de razonamiento para la propiedad ns:conoceA que indica lo siguiente:

<ul>
  <li> SI ns:conoceA es una propiedad simétrica Y existe un sujeto (?s) que ns:ConoceA a un objeto (?o), ENTONCES se infiere que el objeto (?o) también ns:conoceA el sujeto (?s).</li>
</ull>

<br />
<p>Configuración de Apache Jena Fuseki 2.4.1</p>

<ol>
  <li>Ubicación en Windows de la instalación de Apache Jena Fuseki: C:\apache-jena-fuseki-2.4.1</li>
  <li>Copiar los archivos de la ontología y el archivo de regas (modelo.ttl, datos.ttl, reglas.rules) a C:\apache-jena-fuseki-2.4.1\run\databases\</li>
  <li>Crear un archivo llamado "ElQuijote.ttl" en la ubicación C:\apache-jena-fuseki-2.4.1\run\configuration\ con la siguiente información:
      <p>ElQuijote.ttl</p>
      <pre>
@prefix :      <http://base/#> .
@prefix tdb:   <http://jena.hpl.hp.com/2008/tdb#> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix ja:    <http://jena.hpl.hp.com/2005/11/Assembler#> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix fuseki: <http://jena.apache.org/fuseki#> .

#Esta línea es un comentario y no influye en la configuración.

:service1        a                        fuseki:Service ;
        fuseki:dataset                    :dataset ;
        fuseki:name                       "ElQuijote" ;
        fuseki:serviceQuery               "query" , "sparql" ;
        fuseki:serviceReadGraphStore      "get" ;
        fuseki:serviceReadWriteGraphStore "data" ;
        fuseki:serviceUpdate              "update" ;
        fuseki:serviceUpload              "upload" .

:dataset         rdf:type ja:RDFDataset ;
    rdfs:label "ElQuijote" ;
    ja:defaultGraph
      [ rdfs:label "ElQuijote" ;
        a ja:InfModel ;

        #La referencia a modelo.ttl
        ja:content [ja:externalContent <file:///C:/apache-jena-fuseki-2.4.1/run/databases/modelo.ttl> ] ;

        #La referencia a datos.ttl
	ja:content [ja:externalContent <file:///C:/apache-jena-fuseki-2.4.1/run/databases/datos.ttl> ] ;

        #Deshabilitamos el razonador RDFS
        #ja:reasoner [ja:reasonerURL <http://jena.hpl.hp.com/2003/RDFSExptRuleReasoner>] ;

        #Habilitamos el razonador basado en reglas de inferencia e indicamos el archivo de reglas
	ja:reasoner [
            ja:reasonerURL <http://jena.hpl.hp.com/2003/GenericRuleReasoner> ;
            ja:rulesFrom <file:///C:/apache-jena-fuseki-2.4.1/run/databases/reglas.rules> ;			
        ] ; 
      ] ;
     .
      </pre>
   </li>
   <li>Iniciar el servidor Apache Jena Fuseki y ejecutar la siguiente consulta SPARQL sobre el Dataset "ElQuijote":
   <pre>
PREFIX ns: <http://www.example.org/ns#>

SELECT *
WHERE {
  ?s ns:conoceA ?o .
}
   </pre>
   </li>
   <li>La consulta anterior da como resultado lo siguiente por la regla de inferencia en el archivo reglas.rules:
   <pre>
ns:Don_Quijote ns:conoceA   ns:Sancho      --> Esta relación está declarada en datos.ttl
ns:Sancho      ns:conoceA   ns:Don_Quijote --> Esta relación es inferida por la regla indicada en reglas.rules
   </pre>
   </li>
   <li>La siguente consulta debería retornar a todas las personas (Don_Quijote, Sancho y Dulcinea), sin embargo, no retorna nada:
   <pre>
PREFIX ns: <http://www.example.org/ns#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT *
WHERE {
  ?s rdf:type ns:Persona .
}
   </pre>
   <p>Para que la anterior consulta retorne alguna instancia, se requiere una de las siguientes dos opciones:</p>
     <ul>
       <li>Añadir las siguientes reglas al archivo reglas.rules:
          <pre>
[esPersona1: (?s rdf:type ns:Hombre) -> (?s rdf:type ns:Persona)]
[esPersona2: (?s rdf:type ns:Mujer) -> (?s rdf:type ns:Persona)]
          </pre>
       Las reglas anteriores indican que:

       <ul>
         <li> SI un sujeto (?s) es ns:Hombre ó ns:Mujer, ENTONCES ese sujeto (?s) es ns:Persona.</li>
       </ul>
       </li>
       <li>ó, habilitar el razonamiento RDFS que está deshabilitado en el archivo ElQuijote.ttl ya que la clase ns:Persona está definida como la unión de las clases ns:Hombre y ns:Mujer, según lo indicado en el archivo modelo.ttl, y este solo hecho bastaría para que sobre el modelo se infiriera que ns:Don_Quijote, ns:Sancho y ns:Dulcinea son personas.
     </ul>
   </li>
   <li>
    Las siguientes líneas corresponden a una parte del archivo ElQuijote.ttl en donde se deshabilita el razonamiento por reglas de inferencia y se habiliza el razonador RDFS:

    <p>Parte del archivo ElQuijote.ttl</p>
    <pre>
        #Lineas anteriores a la siguiente línea permanecen igual

        #Habilitamos el razonador RDFS
        ja:reasoner [ja:reasonerURL <http://jena.hpl.hp.com/2003/RDFSExptRuleReasoner>] ;

        #Deshabilitamos el razonador basado en reglas de inferencia
	#ja:reasoner [
        #    ja:reasonerURL <http://jena.hpl.hp.com/2003/GenericRuleReasoner> ;
        #    ja:rulesFrom <file:///C:/apache-jena-fuseki-2.4.1/run/databases/reglas.rules> ;			
        #] ; 
       ] ;
      .
    </pre>
    <p>Es conveniente indicar que aquí habilitamos el razonamiento RDFS (Entailment Regimes) y por esta razón, la última consulta SPARQL dará como resultado solo a:</p>
<pre>
 ns:Don_Quijote
 ns:Sancho 
</pre>
<p>¿y qué sucede con ns:Dulcinea? ¿Por qué ns:Dulcinea no aparece como resultado de la consulta?</p>

<p>Nótese como el archivo "datos.ttl" relaciona a ns:DonQuijote con ns:Sancho a través de la propiedad simétrica ns:ConoceA. Nótese también como ns:conoceA tiene como dominio y rango a la clase ns:Persona. Si no defininmos el dominio de la propiedad ns:conoceA, la consulta obtiene cero (0) elementos en su respuesta. 
<br><br>
Lo anterior parece deberse a una limitación de la semántica de OWL 2 basada en RDF, ya que las clases son tratadas como individuos que hacen referencia a elementos del dominio. Sugiero hacer una lectura de la sección indicada a continuación: <a href="https://www.w3.org/TR/sparql11-entailment/#OWLRDFBSEntailments" target="_blank">Entailments under the OWL 2 RDF-Based Semantics.</a>Y en este caso ns:Dulcinea no aparece relacionada con ninguna otra instancia. 
<br><br>
Sin embargo, si habilitamos el razonador OWL, el resultado de la consulta es otro. En esta oportunidad obtenemos como respuesta a ns:Don_Quijote, ns:Sancho y ns:Dulcinea. Es decir, se infiere lo que esperamos del modelo y de los datos. 
<br><br>
Con este mismo razonador OWL, la primera consulta nos da el mismo resultado que obtuvimos con la primera regla de inferencia. Es decir:
<pre>
ns:Don_Quijote ns:conoceA ns:Sancho      --> Relación declarada en datos.ttl
ns:Sancho      ns:conoceA ns:Don_Quijote --> Relación inferida por el razonador OWL
</pre>
¿Por qué el resultado anterior? Porque la propiedad ns:conoceA es simétrica y el razonador OWL infiere (sin necesidad de reglas explícitas) la segunda relación.
<br><br>
Para habilitar el razonador OWL, basta con cambiar el razonador RDFS actual por el siguiente, en el archivo ElQuijote.ttl:</p>
<p>Extracto del archivo: DonQuijote.ttl</p>
<pre>
ja:reasoner [ja:reasonerURL <http://jena.hpl.hp.com/2003/OWLFBRuleReasoner>] ;
</pre>
   </li>
</ol>
<p>Conclusiones</p>
<ul>
<li>Indicamos cómo se puede habilitar el razonamiento y la inferencia en Apache Jena Fuseki 2.4.1.</li>
<li>Mostramos cómo se puede hacer inferencia a través de reglas de razonamiento. Estas reglas pueden ser bastante complejas en expresividad para inferir hechos del modelo de datos RDF.</li>
<li>Mostramos cómo se puede hacer inferencia utilizando razonamiento RDFS (Entailment Regimes). Este razonamiento, aunque limitado por características inherentes a la semántica OWL 2 basada en RDF, infiere ciertos hechos del modelo de datos RDF.</li>
<li>Mostramos como se puede hacer inferencia completa de OWL utilizando el razonador OWLFBRuleReasoner.</li>
<li>De acuerdo a la documentación de Jena, es posible combinar el uso de un razonador con reglas de inferencia, sin embargo, no todos los razonadores soportan reglas de inferencia.</li>
<li>Muy poca documentación se consigue relaconada con este alcance, es decir, específicamente Jena Fuseki. Abunda la información con ejemplos en Java utilizando la API de Apache Jena, sin embargo, para usos mas directos como los que facilita Jena Fuseki, la documentación es muy pobre en explicaciones.</li>
<li>Por lo que he consultado, las URIs de los razonadores diponibles son:
 <ul>
<li>http://jena.hpl.hp.com/2003/OWLMicroFBRuleReasoner</li>
<li>http://jena.hpl.hp.com/2003/RDFSExptRuleReasoner</li>
<li>http://jena.hpl.hp.com/2003/OWLMiniFBRuleReasoner</li>
<li>http://jena.hpl.hp.com/2003/OWLMiniFBRuleReasoner</li>
<li>http://jena.hpl.hp.com/2003/RDFSExptRuleReasoner</li>
<li>http://jena.hpl.hp.com/2003/TransitiveReasoner</li>
<li>http://jena.hpl.hp.com/2003/GenericRuleReasoner</li>
<li>http://jena.hpl.hp.com/2003/DAMLMicroReasonerFactory</li>
<li>http://jena.hpl.hp.com/2003/OWLFBRuleReasoner</li>
 </ul>
La descripción completa del soporte de inferencia en Jena puede consultarse aqui: <a href="https://jena.apache.org/documentation/inference/" target="_blank">Reasoners and rule engines: Jena inference support.</a> Este documento incluye las capacidades y limitaciones de los razonadores. También incluye toda la documentación relacionada con las reglas de inferencia.</a> 
</li>
</ul>
<p>Archivos</p>
<p>Todos los archivos mencionados en este ejemplo pueden descargarse desde aquí de manera independiente: <a href="https://github.com/jfmunozf/Jena-Fuseki-Reasoner-Inference" target="_blank">Jena-Fuseki-Reasoner-Inference
</a></p>

<p>Juan Felipe Muñoz Fernández - 30 Dic 2016</p>
