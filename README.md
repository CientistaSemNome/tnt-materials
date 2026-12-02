# Ontologia de Trajetos Narrativos Temáticos

Materiais suplementares para avaliação da ontologia TNT e de sua aplicação experimental na representação de uma narrativa curatorial com objetos culturais digitais.

O protótipo "Cinema e memória da Primeira Guerra Mundial" reúne onze objetos culturais, onze interpretações narrativas curatoriais e 39 articulações narrativo-curatoriais. O conjunto de dados preparado para a pesquisa contém 7.748 registros de objetos recuperados da Europeana.

## Organização dos arquivos

| Pasta | Conteúdo |
| --- | --- |
| `TBox` | Arquivo `TBox.ttl`, com as declarações das classes, propriedades e relações da ontologia. |
| `ABox` | Quatro arquivos Turtle: objetos culturais e entidades associadas; trajeto; interpretações; articulações. |
| `Vocabulários Controlados` | Arquivo Turtle com sete esquemas SKOS: temas, agentes, lugares, coleções, categorias histórico-temáticas, direitos e tipos de articulação narrativo-curatorial. |
| `Planilhas de dados curados` | Quatro arquivos CSV que organizam os objetos, o trajeto, as interpretações e as articulações. Os identificadores estabelecem referências entre os registros. |
| `Planilhas auditáveis para uso de IA` | Três arquivos CSV para exame das categorias histórico-temáticas, de suas associações aos objetos e dos candidatos à composição do trajeto. |
| `Consultas SPARQL` | Caderno com catorze questões de competência, explicações e consultas para examinar os dados representados. |
| `Diagrama` | Modelo conceitual em formato editável `.drawio` e imagem PNG do diagrama utilizado no artigo. |
| [Interpretações do TNT Cinema e Memória](<Interpretações do TNT Cinema e Memória/CinemaEMemoria.md>) | Introdução, quadro dos onze objetos, interpretações curatoriais integrais, fontes consultadas e encerramento do TNT Cinema e Memória da Primeira Guerra Mundial. Permite a leitura sem depender dos códigos ou dos arquivos RDF; não inclui as 39 articulações e suas justificativas. |
| [Organização hierárquica dos tipos de articulação narrativo-curatorial](<Organização hierárquica dos tipos de articulação narrativo-curatorial/OrganizacaoDosTiposDeArticulacao.md>) | Quadro dos treze conceitos do vocabulário de articulações, com conceitos superiores, definições e exemplos de aplicação ou possibilidades ilustrativas. |

Os arquivos da TBox, dos vocabulários e da ABox são componentes distintos. Os vocabulários organizam conceitos em SKOS; a TBox declara a estrutura ontológica; os módulos da ABox representam os recursos e suas relações.

## Uso no GraphDB

1. Crie um repositório vazio no GraphDB para esta aplicação experimental.
2. Importe o arquivo `TBox/TBox.ttl`, o arquivo Turtle de `Vocabulários Controlados` e os quatro arquivos Turtle de `ABox` no mesmo repositório. Para executar as consultas sem ajustes de grafos, importe todos no grafo padrão.
3. Abra o arquivo de `Consultas SPARQL` e copie o bloco de uma consulta, incluindo seus prefixos, para o editor SPARQL do GraphDB. Não cole o caderno inteiro, pois ele também contém explicações em linguagem natural.
4. Execute a consulta e examine a tabela de resultados. Repita o procedimento para as demais questões aplicáveis.

As planilhas CSV permitem conferir os dados tabulares que correspondem aos recursos instanciados. Não é necessário importá-las para executar as consultas sobre os arquivos Turtle fornecidos.

O repositório disponibiliza arquivos para execução em ambiente próprio, não um serviço público de consulta. O caderno não contém uma exportação completa das respostas; os resultados são produzidos no ambiente em que as consultas forem executadas.

## Representação e limites

- As interpretações registram a leitura de um objeto no contexto do trajeto; as articulações registram aproximações entre dois objetos, com tipos, justificativas e informações de proveniência.
- A aplicação contém apenas uma narrativa. A questão de competência 6, que exige comparar articulações entre narrativas distintas, não dispõe desse cenário nos dados atuais.
- As categorias histórico-temáticas do esquema `WWIEventScheme` não devem ser confundidas com acontecimentos históricos individualizados. A distinção entre essas representações constitui um ponto de refinamento da aplicação.
- As planilhas de auditoria apoiam o exame crítico dos procedimentos assistidos por IA. Sua disponibilização não constitui validação automática das classificações ou das candidaturas.
- O modelo conceitual pode contemplar elementos de ampliação. Para verificar as declarações implementadas, consulte a TBox e os dados da ABox.

## Versão para avaliação

Os identificadores de autoria foram pseudonimizados como `curador_001`. As IRIs locais utilizam a base neutra `https://example.org/tnt/`, aplicada também às referências nas planilhas e consultas. Essas IRIs identificam recursos desta versão e não indicam um serviço disponível nesse endereço.

As relações de atribuição e derivação foram preservadas para permitir o exame da proveniência sem divulgar a identidade pessoal responsável pela curadoria. As referências documentais externas permanecem como fontes para conferência.

## Direitos dos objetos culturais

As declarações de direitos recebidas nos metadados estão registradas nos dados. A presença de um registro neste repositório não concede autorização para reproduzir o objeto cultural ou sua realização digital. Consulte as condições indicadas para cada recurso e por sua instituição provedora.
