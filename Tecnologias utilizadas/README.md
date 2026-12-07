# Ferramentas, Linguagens e Padrões Utilizados no Artigo

Este documento reúne as tecnologias e os recursos semânticos utilizados no artigo **Modelagem ontológica de Trajetos Narrativos Temáticos: representação semântica de objetos culturais e suas articulações curatoriais**. Cada entrada identifica sua função na aplicação experimental e uma fonte oficial de documentação.

As versões indicadas correspondem às identificadas no uso relatado, não necessariamente às versões mais recentes. Os links de documentação são complementares às referências metodológicas e conceituais do artigo.

## Ferramentas

| Tecnologia | Utilização no artigo | Documentação oficial |
| --- | --- | --- |
| Europeana Search API | Recuperação dos metadados do corpus de 7.748 objetos culturais digitais, mediante consulta e paginação por cursor, com respostas em JSON. | Europeana Foundation. [Search API Documentation](https://europeana.atlassian.net/wiki/spaces/EF/pages/2385739812). |
| OpenRefine | Análise exploratória, tratamento, normalização e enriquecimento dos metadados e preparação das planilhas curatoriais. | OpenRefine. [User Manual](https://openrefine.org/docs). |
| Ontotext Refine | Mapeamento das planilhas para classes e propriedades da ontologia, geração de RDF e exportação em Turtle. | Ontotext. [Refine Documentation](https://platform.ontotext.com/ontorefine/). |
| GraphDB 11.4.0 | Integração da TBox, da CBox e da ABox, execução das consultas SPARQL e visualização do fragmento do grafo. | Ontotext. [GraphDB 11.4 Documentation](https://graphdb.ontotext.com/documentation/11.4/). |
| VocBench 15.2.0 | Importação e exploração do vocabulário SKOS de tipos de articulação narrativo-curatorial. | VocBench. [Documentation](https://vocbench.uniroma2.it/doc/). |
| RDFLib | Leitura e verificação sintática dos arquivos RDF e conferências de correspondência entre os dados tabulares e os recursos e relações representados. | RDFLib. [Documentation](https://rdflib.readthedocs.io/en/stable/). |
| Apache Jena, componente RIOT | Verificação sintática dos arquivos RDF serializados em Turtle. | Apache Software Foundation. [Reading and Writing RDF in Apache Jena](https://jena.apache.org/documentation/io/). |
| Visual Studio Code | Ambiente de edição dos arquivos e integração com a ferramenta Codex. | Microsoft. [Visual Studio Code Documentation](https://code.visualstudio.com/docs). |
| OpenAI Codex | Assistência ao tratamento e enriquecimento dos metadados, à estruturação das planilhas e dos vocabulários e à identificação de objetos pertinentes à investigação narrativa, integrado ao Visual Studio Code. | OpenAI. [Codex IDE Extension](https://developers.openai.com/codex/ide/). |
| GPT-5.5 | Modelo de IA declarado no artigo para a assistência realizada por meio do Codex, sob supervisão do pesquisador-curador. | OpenAI. [GPT-5.5 Model](https://developers.openai.com/api/docs/models/gpt-5.5). |
| GitHub | Disponibilização e documentação dos materiais suplementares: dados, vocabulários, planilhas, consultas, resultados e auditorias. | GitHub. [GitHub Docs](https://docs.github.com/). |
| diagrams.net/draw.io | Elaboração do diagrama do modelo conceitual ontológico. | diagrams.net/draw.io. [Documentação](https://www.drawio.com/docs/). |

OpenRefine e Ontotext Refine são identificados separadamente: o primeiro foi utilizado na exploração e curadoria dos metadados; o segundo, no mapeamento e na geração de RDF. Codex designa a ferramenta de assistência; GPT-5.5, o modelo declarado para essa assistência.

O uso de IA foi supervisionado pelo pesquisador-curador e documentado nas [planilhas de auditoria](<../Planilhas auditáveis para uso de IA/>). A assistência computacional não substitui a responsabilidade pelas interpretações e justificativas curatoriais. As verificações com RDFLib e RIOT também não constituem, por si sós, validação histórica das interpretações ou avaliação integral da consistência lógica da ontologia.

## Linguagens e Padrões

### Representação e Consulta

| Recurso | Utilização no artigo | Documentação oficial |
| --- | --- | --- |
| RDF — Resource Description Framework | Representação dos recursos e de suas relações em triplas, integrando os componentes do grafo de conhecimento. | W3C. [RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/). |
| RDFS — RDF Schema | Declaração de classes, hierarquias e domínios e alcances de propriedades. | W3C. [RDF Schema 1.1](https://www.w3.org/TR/rdf-schema/). |
| OWL — Web Ontology Language | Formalização da ontologia TNT na TBox. As cardinalidades apresentadas no diagrama não foram implementadas como restrições OWL. | W3C. [OWL 2 Web Ontology Language Document Overview](https://www.w3.org/TR/owl2-overview/). |
| SKOS — Simple Knowledge Organization System | Estruturação dos três vocabulários da CBox, com conceitos, rótulos, definições, relações hierárquicas e correspondências semânticas. | W3C. [SKOS Reference](https://www.w3.org/TR/skos-reference/). |
| SPARQL | Consulta aos dados RDF e verificação das questões de competência, incluindo a recuperação da estrutura das articulações e da proveniência registrada. | W3C. [SPARQL 1.1 Query Language](https://www.w3.org/TR/sparql11-query/). |
| Turtle | Serialização dos seis arquivos RDF distribuídos em [TBox](../RDF/TBox/), [CBox](../RDF/CBox/) e [ABox](../RDF/ABox/). | W3C. [RDF 1.1 Turtle](https://www.w3.org/TR/turtle/). |

### Proveniência e Tipos de Dados

| Recurso | Utilização no artigo | Documentação oficial |
| --- | --- | --- |
| PROV-O | Representação das interpretações e articulações como entidades, de seus responsáveis e das relações de atribuição e derivação. | W3C. [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/). |
| DCMI Metadata Terms | Reúso de `dcterms:created` para registrar as datas de criação das interpretações e articulações. | Dublin Core Metadata Initiative. [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/). |
| XSD — XML Schema Datatypes | Tipagem dos valores literais, incluindo datas, anos, textos, URIs e posições de apresentação das interpretações. | W3C. [XML Schema Definition Language: Datatypes](https://www.w3.org/TR/xmlschema11-2/). |

### Formatos dos Materiais

| Formato | Utilização no artigo | Especificação |
| --- | --- | --- |
| JSON — JavaScript Object Notation | Respostas da Search API e exportação de configurações de mapeamento. Os JSON disponibilizados na pasta [Arquivos individuais JSON](<../Arquivos individuais JSON/>) são respostas paginadas da Search API, com a chave removida para publicação. | IETF. [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259). |
| CSV — Comma-Separated Values | Distribuição das quatro planilhas de dados curados e das três planilhas de auditoria do uso de IA. | IETF. [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180). |

### Modelo dos Metadados de Origem

| Modelo | Utilização no artigo | Documentação oficial |
| --- | --- | --- |
| EDM — Europeana Data Model | Referência para compreender os metadados da Europeana e distinguir objetos culturais, realizações digitais, agregações e entidades contextuais, subsidiando a modelagem local. | Europeana Foundation. [EDM Definitions](https://europeana.atlassian.net/wiki/spaces/EF/pages/3138879489). |

O EDM foi consultado como modelo dos dados de origem. Essa utilização não equivale à importação integral do EDM na ontologia TNT.

### Recursos Semânticos Externos

Os recursos abaixo foram utilizados como referências terminológicas, geográficas e de direitos; não são ferramentas de execução ou linguagens de programação.

| Recurso | Utilização no artigo | Fonte oficial |
| --- | --- | --- |
| Getty Art & Architecture Thesaurus — AAT | Correspondências semânticas com conceitos do vocabulário temático `WWIThemeScheme`. | Getty. [Getty Vocabularies](https://www.getty.edu/research-conservation/tools-databases/vocabularies/). |
| Getty Thesaurus of Geographic Names — TGN | Correspondências para identificação de lugares associados aos objetos culturais. | Getty. [Getty Vocabularies](https://www.getty.edu/research-conservation/tools-databases/vocabularies/). |
| FAST — Faceted Application of Subject Terminology | Correspondências semânticas com conceitos do vocabulário temático `WWIThemeScheme`. | OCLC. [FAST](https://www.oclc.org/en/fast.html). |
| Wikidata | Correspondências semânticas com conceitos do vocabulário temático `WWIThemeScheme`. | Wikidata. [Introduction](https://www.wikidata.org/wiki/Wikidata:Introduction). |
| Creative Commons | Referência para correspondências entre conceitos de `WWIRightsScheme` e recursos de licenças e instrumentos de direitos. | Creative Commons. [CC Licenses](https://creativecommons.org/cc-licenses/). |
| RightsStatements.org | Referência para correspondências entre conceitos de `WWIRightsScheme` e declarações de direitos. | RightsStatements.org. [Portal oficial](https://rightsstatements.org/en/). |

As correspondências registradas não implicam importação integral desses recursos nem realização de consultas federadas. As condições de acesso e reúso dos objetos devem ser verificadas nas declarações das instituições provedoras.

Documentação técnica consultada em 7 de dezembro de 2026.
