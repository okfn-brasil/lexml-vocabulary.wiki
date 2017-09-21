Welcome to the lexml-vocabulary wiki!

Lembretes


* Documentação em docs e docs/pt para depois tratar com mkdocs

* Copiar versão 1 aqui numa pasta _dumps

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

## Bugs na versão 1
...

### autoridade.rdf.xml

* `<skos:Concept rdf:about="federal" rdf:id="2">` WARN  riot, {W103} rdf:id is not a recognized RDF property or type.

* `<skos:prefLabel xml:lang="pt-BR" rdf:nodeID="label_5" lexml:faceta="Federal">Federal</skos:prefLabel>` ERROR riot    {E201} The attributes on this property element, are not permitted with any content; expecting end element tag.
