 <p>In this post, I will show you how to configure Apache Jena Fuseki 2.4.1 to enable inferece support using SPARQL 1.1. This is it what we will do:</p>

<ol>
 <li>Enable inference using Jena Rules reasoning.</li>
 <li>Enable inference using RDFS Entailment Regimes reasoning.</li>
 <li>Enable inference using OWL reasoning.</li>
</ol>

<p>Content:</p>
<ul>
  <li><a href="#links">Some useful links</a></li>
  <li><a href="#ontology">Ontology files</a>
    <ul>
      <li><a href="#model">model.ttl</a></li>
      <li><a href="#data">data.ttl</a></li>
      <li><a href="#rules">myrules.rules</a></li>
    </ul>
  </li>
  <li><a href="#configuration">Apache Jena Fuseki 2.4.1 configuration</a></li>
    <ul>
     <li><a href="#quijote">ElQuijote.ttl</a></li>
    </ul>
  <li><a href="#files">Files</a></li>
  <li><a href="#citing">Citing this post</a></li>
</ul>


<p id="links">Some useful links:</p>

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

<p id="ontology">Ontology files:</p>

<p>We have the ontology files below. We will use these files to infer new knowledge using SPARQL 1.1 querys through reasoners. We will use two files: one for the data model (model.ttl) and another for the instances of the data model (data.ttl):</p>

<p id="model">model.ttl</p>
<pre>
@prefix ns:   &lt;http://www.example.org/ns#&gt; .
@prefix rdf:  &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt; .
@prefix rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt; .
@prefix owl:  &lt;http://www.w3.org/2002/07/owl#&gt; .
@prefix xsd:  &lt;http://www.w3.org/2001/XMLSchema#&gt; .

ns:Person       rdf:type        owl:Class .
ns:Person       owl:unionOf     (ns:Man ns:Woman) .
ns:Man          rdf:type        owl:Class .
ns:Woman        rdf:type        owl:Class .
ns:knows        rdf:type        owl:SymmetricProperty .
ns:knows        rdfs:domain     ns:Person .
ns:knows        rdfs:range      ns:Person .
ns:Horse        rdf:type        owl:Class .
</pre>


<p id="data">data.ttl</p>

<pre>
@prefix ns:   &lt;http://www.example.org/ns#&gt; .
@prefix rdf:  &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt; .
@prefix rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt; .
@prefix owl:  &lt;http://www.w3.org/2002/07/owl#&gt; .
@prefix xsd:  &lt;http://www.w3.org/2001/XMLSchema#&gt; .

ns:Sancho       rdf:type    ns:Man .
ns:Don_Quijote  rdf:type    ns:Man .
ns:Don_Quijote  ns:knows    ns:Sancho .
ns:Rocinante    rdf:type    ns:Horse .
ns:Dulcinea     rdf:type    ns:Woman .
</pre>

<p>We will define some reasoner rules in the following file: myrules.rules</p>

<p id="rules">myrules.rules</p>

<pre>
@prefix ns:   &lt;http://www.example.org/ns#&gt; .
@prefix rdf:  &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt; .
@prefix rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt; .
@prefix owl:  &lt;http://www.w3.org/2002/07/owl#&gt; .
@prefix xsd:  &lt;http://www.w3.org/2001/XMLSchema#&gt; .

[ruleKnows: (ns:knows rdf:type owl:SymmetricProperty) (?s ns:knows ?o) -&gt; (?o ns:knows ?s)]
</pre>

<p>The rules file above defines a reasoning rules for the property ns:knows that declares:</p>

<ul>
  <li>IF ns:knows is a symmetric property AND exist a subject (?s) that ns:knows an object (?o), THEN, object (?o) ns:knows subject (?s) too.</li>
</ul>

<br />
<p id="#configuration">Apache Jena Fuseki 2.4.1 configuration:</p>

<ol>
  <li>Location of Apache Jena Fuseki installation (Windows): C:\apache-jena-fuseki-2.4.1\</li>
  <li>Copy the ontology and rule files (model.ttl, data.ttl, myrules.rules) to C:\apache-jena-fuseki-2.4.1\run\databases\</li>
  <li>Create a new file called "ElQuijote.ttl" (or whatever you like) in the location C:\apache-jena-fuseki-2.4.1\run\configuration\ with the following lines:
      <p id="quijote">ElQuijote.ttl</p>
      <pre>
@prefix :      &lt;http://base/#&gt; .
@prefix tdb:   &lt;http://jena.hpl.hp.com/2008/tdb#&gt; .
@prefix rdf:   &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt; .
@prefix ja:    &lt;http://jena.hpl.hp.com/2005/11/Assembler#&gt; .
@prefix rdfs:  &lt;http://www.w3.org/2000/01/rdf-schema#&gt; .
@prefix fuseki: &lt;http://jena.apache.org/fuseki#&gt; .

#This line is a comment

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

        #Reference to model.ttl file
        ja:content [ja:externalContent &lt;file:///C:/apache-jena-fuseki-2.4.1/run/databases/model.ttl&gt; ] ;

        #Reference to data.ttl file
        ja:content [ja:externalContent &lt;file:///C:/apache-jena-fuseki-2.4.1/run/databases/data.ttl&gt; ] ;

        #Disable OWL based reasoner
        #ja:reasoner [ja:reasonerURL &lt;http://jena.hpl.hp.com/2003/OWLFBRuleReasoner&gt;] ;

        #Disable RDFS based reasoner
        #ja:reasoner [ja:reasonerURL &lt;http://jena.hpl.hp.com/2003/RDFSExptRuleReasoner&gt;] ;

        #Enable Jena Rules based reasoner and we point the location of myrules.rules file
        ja:reasoner [
            ja:reasonerURL &lt;http://jena.hpl.hp.com/2003/GenericRuleReasoner&gt; ;
            ja:rulesFrom &lt;file:///C:/apache-jena-fuseki-2.4.1/run/databases/myrules.rules&gt; ;			
        ] ; 
      ] ;
     .
      </pre>
   </li>
   <li>Start Apache Jena Fuseki server and execute the following SPARQL querys on "ElQuijote" dataset:
   <pre>
PREFIX ns: &lt;http://www.example.org/ns#&gt;

SELECT *
WHERE {
  ?s ns:knows ?o .
}
   </pre>
   </li>
   <li>The following lines are the resultset of the query above. These lines are the result of the rules based reasoner given myrules.rules file:
   <pre>
ns:Don_Quijote ns:knows   ns:Sancho      --&gt; This relationship is declared in data.ttl
ns:Sancho      ns:knows   ns:Don_Quijote --&gt; This relationship was inferred given the rule in myrules.rules file
   </pre>
   </li>
   <li>The following query should return all persons defined in data.ttl (Don_Quijote, Sancho and Dulcinea), however, returns nothing:
   <pre>
PREFIX ns: &lt;http://www.example.org/ns#&gt;
PREFIX rdf: &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt;

SELECT *
WHERE {
  ?s rdf:type ns:Person .
}
   </pre>
   <p>To that the previous query returns the expected instances: ns:Don_Quijote, ns:Sancho and ns:Dulcinea, it is required one of the following options:</p>
     <ul>
       <li>Add the lines below to myrules.rules file:
          <pre>
[isPerson1: (?s rdf:type ns:Man) -&gt; (?s rdf:type ns:Person)]
[isPerson2: (?s rdf:type ns:Woman) -&gt; (?s rdf:type ns:Person)]
          </pre>
       Previuos rules indicates: IF a subject (?s) is ns:Man or ns:Woman, THEN that subject (?s) is a ns:Person.
       </li>
       <li>or we can enable RDFS based reasoner that is disabled in ElQuijote.ttl file since ns:Persona class is declared as the union (owl:unionOf) of ns:Man and ns:Woman classes, as it is declared in model.ttl file, and this fact is enough to infer on data model (model.ttl) and its instances (data.ttl), that ns:Don_Quijote, ns:Sancho and ns:Dulcinea are persons.
     </ul>
   </li>
   <li>
    In the following lines from ElQuijote.ttl file (excerpt) we've disabled Jena Rules based reasoner and enabled RDFS based reasoner:

    <p>ElQuijote.ttl (excerpt)</p>
    <pre>
        #Lines before the next ones remains untouchable:

        #Enable RDFS based reasoner &lt;-- Changed below
        ja:reasoner [ja:reasonerURL &lt;http://jena.hpl.hp.com/2003/RDFSExptRuleReasoner&gt;] ;

        #Disable Jena Rules based reasoner and its rules file myrules.rules &lt;-- Changed below
        #ja:reasoner [
        #    ja:reasonerURL &lt;http://jena.hpl.hp.com/2003/GenericRuleReasoner&gt; ;
        #    ja:rulesFrom &lt;file:///C:/apache-jena-fuseki-2.4.1/run/databases/myrules.rules&gt; ;			
        #] ; 
       ] ;
      .
    </pre>
    <p>In this configuration we've enabled RDFS based reasoner (Entailment Regimes) and because of this, the last SPARQL query resultset is:</p>
<pre>
 ns:Don_Quijote
 ns:Sancho 
</pre>
<p>And what happend with ns:Dulcinea? Why ns:Dulcinea does not included in the resultset?</p>

<p>Notice how ns:Don_Quijote and ns:Sancho are related through ns:knows symmetric property in data.ttl file. Notice how ns:knows property has a ns:Person class as a domain and range. If the domain of the ns:knows property is omitted (i.e, deleted), last SPARQL query obtains an empty resultset. 
<br><br>
This is because a limitation in the the OWL 2 RDF-Based semantics, since classes are treated as individuals that refer to elements of the domain. I suggest a reading of the following document: <a href="https://www.w3.org/TR/sparql11-entailment/#OWLRDFBSEntailments" target="_blank">Entailments under the OWL 2 RDF-Based Semantics.</a>And in this case, ns:Dulcinea isn't realated with any other instance of the domain of the class ns:Person. 
<br><br>
However, if we enable the OWL based reasoner, the last SPARQL query resultset is not empty, I mean, we obtain the expected inferred instances: ns:Don_Quijote, ns:Sancho and ns:Dulcinea.
<br><br>
With OWL based reasoner, the first SPARQL query has the same resultset that we got with the rule "ruleKnows" in myrules.rules file. I mean:
<pre>
ns:Don_Quijote ns:conoceA ns:Sancho      --&gt; This relationship is declared in data.ttl 
ns:Sancho      ns:conoceA ns:Don_Quijote --&gt; This relationship was inferred by the OWL based reasoner
</pre>
Why the last resultset? Because ns:knows property is a symmetric property and OWL based reasoner infers the second relationship in the resultset without using explit rules.
<br><br>
To enable OWL based reasoner, disable the current RDFS based reasoner and enable the following lines in ElQuijote.ttl file:</p>

<p>ElQuijote.ttl (excerpt)</p>
<pre>
        #Lines before the next ones remains untouchable:

        #Enable OWL based reasoner &lt;-- Changed below
        ja:reasoner [ja:reasonerURL &lt;http://jena.hpl.hp.com/2003/OWLFBRuleReasoner&gt;] ;

        #Disable RDFS based reasoner &lt;-- Changed below
        #ja:reasoner [ja:reasonerURL &lt;http://jena.hpl.hp.com/2003/RDFSExptRuleReasoner&gt;] ;

        #Disable Jena Rules based reasoner and its rules file myrules.rules
        #ja:reasoner [
        #    ja:reasonerURL &lt;http://jena.hpl.hp.com/2003/GenericRuleReasoner&gt; ;
        #    ja:rulesFrom &lt;file:///C:/apache-jena-fuseki-2.4.1/run/databases/myrules.rules&gt; ;			
        #] ;
       ] ;
      . 
</pre>
   </li>
</ol>
<p id="conclusions">Conclusions</p>
<ul>
<li>We show how to enable inference and reasoning in en Apache Jena Fuseki 2.4.1.</li>
<li>We show how to do inference with Apache Jena Fuseki using reasoning rules (Jena Rules). These rules can be very complex in expressiveness to infer any fact from the data model and its instances.</li>
<li>We show how to do inference in Apache Jena Fuseki using RDFS based reasoning (Entailment Regimes). This reasoner is limited by features inherent to OWL 2 RDF-Based semantics and infers some facts from the data model.</li>
<li>We show you how to do complete inference in Apache Jena Fuseki using OWL based reasoner (without Jena Rules).</li>
<li>According to the Jena documentation, it is possible to use a reasoner and inference rules file with reasoners, however, not all reasoners support inference rules.</li>
<li>Very poor official documentation on this topic we get, I mean, Apache Jena Fuseki inference/reasoning topic. There is a lot of documentation with Java examples using Apache Jena API, however, to enable inference/reasoning using Apache Jena Fuseki, the documentation is very poor in examples and explanations.</li>
<li>From what I have searched, reasoners available in Apache Jena Fuseki URIs, are:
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
For a complete inference support in Apache Jena, go to: <a href="https://jena.apache.org/documentation/inference/" target="_blank">Reasoners and rule engines: Jena inference support.</a> This document describe reasoners capabilities and limitations. This documen also describes Jena Rules.</a> 
</li>
</ul>
<p id="files">Files</p>
<p>All files used in this document can be download from: <a href="https://github.com/jfmunozf/Jena-Fuseki-Reasoner-Inference" target="_blank">Jena-Fuseki-Reasoner-Inference
</a></p>

<p id="citing">Citing this post:
<br><br>
Muñoz-Fernández, J. F. (2016, December 30). Configuring Apache Jena Fuseki 2.4.1 inference and reasoning support using SPARQL 1.1: Jena inference rules, RDFS Entailment Regimes and OWL reasoning. Retrieved January 03, 2017, from http://www.juanfelipe.info/node/182 
</p>
