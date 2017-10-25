Welcome to the lexml-vocabulary wiki!

Our [official drafts here](https://docs.google.com/document/d/1wZ2B4nmw9EZ-XlxqY6u2qj0C8p96d4hFXwWUApwL6Ic/).
 
Lembretes
* Versionamento e API/repositorio de referência http://semver.org/

* [planilha com vocabulários v1](https://docs.google.com/spreadsheets/d/1FbRVToE2Yu2I7_jfL0mD_MaxWe-m9aKM6ukPqkpju64/).

* Para tornar a sua vida mais fácil com CSV, use CSVkit, http://csvkit.rtfd.org

* Documentação em docs e docs/pt para depois tratar com mkdocs

* Copiar versão 1 aqui numa pasta _dumps

* ... infraestrutura independente para serviços http://okfnlabs.org/about/resources/

* ...

-----

## OBJETIVO

Revisar os três principais vocabulários de 
  http://dadosabertos.senado.leg.br/dataset/vocabul-rios-controlados-da-urn-lex
que são: localidades (jurisdições), autoridades e tipos de documento.
A revisão consiste de:

1. Corrigir inconsistências e erros de grafia.
2. Alinhar com ontologias existentes, principalmente Wikidata que permite acréscimo e estabilização de vocabulários: acrescentando identificadores de conceito nos itens de hierarquia superior.
3. Acrescentar novos itens,  em especial nos tipos de documento, tendo em vista expansão para abrigar contratos, editais, etc. 

A revisão teria o suporte e desenvolvimento de uma base de dados SQL que passaria também a ser o integrador e gerador dos arquivos-fonte.

----

## Decisões de projeto
... Usar PostgreSQL v9.6+ e representação JSON-LD complementando a representação tabular do tesauro... Uso da Wikidata para mapear as principais entidades...

## Bugs na versão 1
... 

### Bugs gerais de conversão

Conforme [respostas da comunidade Stack](https://stackoverflow.com/q/18631580/287948) temos as seguintes ferramentas, todas as 3 oferecendo respostas e erros diferentes,

* **rdf-translator.appspot.com**: autoridade e tipoDocumento, por serem arquivos pequenos, puderam ser testados com http://rdf-translator.appspot.com/  que gerou JSON-LD consistente porém sem labels e IDs esperados.

* **[RDFLib](https://github.com/RDFLib/rdflib)**: .. falta testar

* **Apache.Jena/riot**: testes parciais ainda falta discutir... Alguns bugs abaixo. (o @context aparece depois de @graph).

### autoridade.rdf.xml

* `<skos:Concept rdf:about="federal" rdf:id="2">` WARN  riot, {W103} rdf:id is not a recognized RDF property or type.

* `<skos:prefLabel xml:lang="pt-BR" rdf:nodeID="label_5" lexml:faceta="Federal">Federal</skos:prefLabel>` ERROR riot    {E201} The attributes on this property element, are not permitted with any content; expecting end element tag.
