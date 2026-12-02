# Questões de competência e consultas SPARQL

Este documento reúne as questões de competência da ontologia TNT no recorte do artigo, suas consultas SPARQL e os resultados obtidos no repositório `artigo_TNT` do GraphDB.

## QC1 — Quais objetos culturais compõem uma determinada narrativa?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>

SELECT DISTINCT ?objeto ?titulo
WHERE {
  VALUES ?narrativa { rec:mn_0001 }

  ?narrativa a tnt:MediaNarrative ;
             tnt:connectsObject ?objeto .

  ?objeto a tnt:CulturalObject .

  OPTIONAL {
    ?objeto tnt:title ?titulo .
  }
}
ORDER BY ?objeto ?titulo
```

### Resultado obtido

A consulta retornou onze objetos culturais integrantes do TNT Cinema e Memória da Primeira Guerra Mundial, identificado por `rec:mn_0001`. A ordenação é pelo identificador do objeto, não pela ordem de apresentação no trajeto.

| objeto | titulo |
| --- | --- |
| `rec:ocd-ww1-propaganda_0057` | Les Fêtes de la Victoire |
| `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg |
| `rec:ocd-ww1-propaganda_2532` | Inhuldiging van standbeeld gn. Jacques |
| `rec:ocd-ww1-propaganda_2561` | INDEPENDENCIA (sic) TXECOSLOVACA, LA |
| `rec:ocd-ww1-propaganda_2585` | PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN |
| `rec:ocd-ww1-propaganda_2663` | Datorie si sacrificiu |
| `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu |
| `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] |
| `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] |
| `rec:ocd-ww1-propaganda_3387` | LEST WE FORGET [Main] |

## QC2 — Quais objetos estão articulados entre si em uma determinada narrativa?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>

SELECT DISTINCT ?origem ?tituloOrigem ?destino ?tituloDestino
WHERE {
  VALUES ?narrativa { rec:mn_0001 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa ;
               tnt:sourceObject ?origem ;
               tnt:targetObject ?destino .

  OPTIONAL { ?origem tnt:title ?tituloOrigem . }
  OPTIONAL { ?destino tnt:title ?tituloDestino . }
}
ORDER BY ?origem ?destino ?tituloOrigem ?tituloDestino
```

### Resultado obtido

A consulta retornou 31 pares orientados distintos de objetos culturais no TNT Cinema e Memória da Primeira Guerra Mundial. As 39 articulações registradas podem envolver um mesmo par com diferentes tipos; nesta consulta, o `DISTINCT` reúne essas ocorrências em uma única linha por par e respectivos títulos. Pares com origem e destino invertidos permanecem distintos. A orientação registrada não implica necessariamente causalidade ou sucessão cronológica.

| origem | tituloOrigem | destino | tituloDestino |
| --- | --- | --- | --- |
| `rec:ocd-ww1-propaganda_0057` | Les Fêtes de la Victoire | `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] |
| `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg | `rec:ocd-ww1-propaganda_2532` | Inhuldiging van standbeeld gn. Jacques |
| `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg | `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu |
| `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg | `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] |
| `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg | `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] |
| `rec:ocd-ww1-propaganda_2532` | Inhuldiging van standbeeld gn. Jacques | `rec:ocd-ww1-propaganda_2561` | INDEPENDENCIA (sic) TXECOSLOVACA, LA |
| `rec:ocd-ww1-propaganda_2532` | Inhuldiging van standbeeld gn. Jacques | `rec:ocd-ww1-propaganda_2585` | PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN |
| `rec:ocd-ww1-propaganda_2532` | Inhuldiging van standbeeld gn. Jacques | `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu |
| `rec:ocd-ww1-propaganda_2585` | PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN | `rec:ocd-ww1-propaganda_2561` | INDEPENDENCIA (sic) TXECOSLOVACA, LA |
| `rec:ocd-ww1-propaganda_2585` | PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN | `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] |
| `rec:ocd-ww1-propaganda_2663` | Datorie si sacrificiu | `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg |
| `rec:ocd-ww1-propaganda_2663` | Datorie si sacrificiu | `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu |
| `rec:ocd-ww1-propaganda_2663` | Datorie si sacrificiu | `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] |
| `rec:ocd-ww1-propaganda_2663` | Datorie si sacrificiu | `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] |
| `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu | `rec:ocd-ww1-propaganda_2585` | PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN |
| `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu | `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] |
| `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu | `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] |
| `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] | `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] | `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] | `rec:ocd-ww1-propaganda_2663` | Datorie si sacrificiu |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] | `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] | `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] | `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] |
| `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] | `rec:ocd-ww1-propaganda_0057` | Les Fêtes de la Victoire |
| `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] | `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg |
| `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] | `rec:ocd-ww1-propaganda_2561` | INDEPENDENCIA (sic) TXECOSLOVACA, LA |
| `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] | `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] |
| `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] | `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] |
| `rec:ocd-ww1-propaganda_3348` | the FIRST WORLD WAR [Main] | `rec:ocd-ww1-propaganda_3387` | LEST WE FORGET [Main] |
| `rec:ocd-ww1-propaganda_3387` | LEST WE FORGET [Main] | `rec:ocd-ww1-propaganda_0057` | Les Fêtes de la Victoire |
| `rec:ocd-ww1-propaganda_3387` | LEST WE FORGET [Main] | `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg |

## QC3 — Que tipo de articulação narrativo-curatorial existe entre dois objetos em uma determinada narrativa?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT DISTINCT ?articulacao ?origem ?destino ?tipo ?rotulo
WHERE {
  VALUES ?narrativa { rec:mn_0001 }

  VALUES (?objeto1 ?objeto2) {
    (rec:ocd-ww1-propaganda_3387
     rec:ocd-ww1-propaganda_2524)
  }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa ;
               tnt:sourceObject ?origem ;
               tnt:targetObject ?destino ;
               tnt:hasArticulationType ?tipo .

  FILTER (
    (?origem = ?objeto1 && ?destino = ?objeto2)
    ||
    (?origem = ?objeto2 && ?destino = ?objeto1)
  )

  OPTIONAL {
    ?tipo skos:prefLabel ?rotulo .
  }
}
ORDER BY ?tipo ?origem ?destino ?articulacao ?rotulo
```

### Resultado obtido

A consulta retornou três articulações entre os objetos LEST WE FORGET [Main] (`rec:ocd-ww1-propaganda_3387`) e Blockade... und U-Boot-Krieg (`rec:ocd-ww1-propaganda_2524`), no TNT Cinema e Memória da Primeira Guerra Mundial. Todas possuem o primeiro objeto como origem e o segundo como destino, com tipos distintos. Os rótulos foram retornados em inglês, conforme registrados em `skos:prefLabel`. O prefixo `tntarticulation:` abrevia `https://example.org/tnt/articulations/`.

| articulacao | origem | destino | tipo | rotulo |
| --- | --- | --- | --- | --- |
| `rec:cna_0012` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:AlternativePerspective` | "Alternative Perspective"@en |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:ContentDeepening` | "Content Deepening"@en |
| `rec:cna_0011` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedTheme` | "Shared Theme"@en |

## QC4 — Com quais outros objetos um determinado objeto cultural se articula dentro de uma narrativa?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>

SELECT DISTINCT ?outroObjeto ?titulo
WHERE {
  VALUES ?narrativa { rec:mn_0001 }
  VALUES ?objetoConsultado { rec:ocd-ww1-propaganda_3348 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa .

  {
    ?articulacao tnt:sourceObject ?objetoConsultado ;
                 tnt:targetObject ?outroObjeto .
  }
  UNION
  {
    ?articulacao tnt:targetObject ?objetoConsultado ;
                 tnt:sourceObject ?outroObjeto .
  }

  FILTER (?outroObjeto != ?objetoConsultado)

  OPTIONAL {
    ?outroObjeto tnt:title ?titulo .
  }
}
ORDER BY ?titulo ?outroObjeto
```

### Resultado obtido

A consulta retornou oito objetos distintos articulados a the FIRST WORLD WAR [Main] (`rec:ocd-ww1-propaganda_3348`) no TNT Cinema e Memória da Primeira Guerra Mundial. O objeto consultado foi considerado tanto na posição de origem quanto na de destino, sem atribuir simetria aos tipos de articulação. Cada objeto relacionado aparece uma única vez, independentemente da quantidade de articulações envolvendo o par.

| outroObjeto | titulo |
| --- | --- |
| `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg |
| `rec:ocd-ww1-propaganda_2663` | Datorie si sacrificiu |
| `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu |
| `rec:ocd-ww1-propaganda_2561` | INDEPENDENCIA (sic) TXECOSLOVACA, LA |
| `rec:ocd-ww1-propaganda_3387` | LEST WE FORGET [Main] |
| `rec:ocd-ww1-propaganda_0057` | Les Fêtes de la Victoire |
| `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] |

## QC5 — Um mesmo objeto estabelece diferentes tipos de articulação com outros objetos dentro da mesma narrativa?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT DISTINCT
  ?outroObjeto ?titulo ?tipo ?rotulo ?origem ?destino
WHERE {
  VALUES ?narrativa { rec:mn_0001 }
  VALUES ?objetoConsultado { rec:ocd-ww1-propaganda_3348 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa ;
               tnt:sourceObject ?origem ;
               tnt:targetObject ?destino ;
               tnt:hasArticulationType ?tipo .

  {
    ?articulacao tnt:sourceObject ?objetoConsultado ;
                 tnt:targetObject ?outroObjeto .
  }
  UNION
  {
    ?articulacao tnt:targetObject ?objetoConsultado ;
                 tnt:sourceObject ?outroObjeto .
  }

  FILTER (?outroObjeto != ?objetoConsultado)

  OPTIONAL { ?outroObjeto tnt:title ?titulo . }
  OPTIONAL { ?tipo skos:prefLabel ?rotulo . }
}
ORDER BY ?titulo ?tipo ?origem ?destino ?outroObjeto ?rotulo
```

### Resultado obtido

A consulta retornou treze linhas envolvendo os oito objetos articulados a the FIRST WORLD WAR [Main] (`rec:ocd-ww1-propaganda_3348`), no TNT Cinema e Memória da Primeira Guerra Mundial. Foram recuperados quatro tipos distintos: sequência cronológica, continuidade histórica, recapitulação histórica e representação de conteúdo compartilhado. Os rótulos abaixo preservam os valores em inglês retornados pelo GraphDB. O resultado evidencia diferentes tipos de articulação envolvendo um mesmo objeto no contexto da mesma narrativa, preservando as posições de origem e destino.

| outroObjeto | titulo | tipo | rotulo | origem | destino |
| --- | --- | --- | --- | --- | --- |
| `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2524` |
| `rec:ocd-ww1-propaganda_2524` | Blockade... und U-Boot-Krieg | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3348` |
| `rec:ocd-ww1-propaganda_2663` | Datorie si sacrificiu | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3348` |
| `rec:ocd-ww1-propaganda_2664` | Ecaterina Teodoroiu | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3348` |
| `rec:ocd-ww1-propaganda_2561` | INDEPENDENCIA (sic) TXECOSLOVACA, LA | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2561` |
| `rec:ocd-ww1-propaganda_2561` | INDEPENDENCIA (sic) TXECOSLOVACA, LA | `tntarticulation:HistoricalContinuity` | "Historical Continuity"@en | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2561` |
| `rec:ocd-ww1-propaganda_3387` | LEST WE FORGET [Main] | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3387` |
| `rec:ocd-ww1-propaganda_0057` | Les Fêtes de la Victoire | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_0057` |
| `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_3262` | `rec:ocd-ww1-propaganda_3348` |
| `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3262` |
| `rec:ocd-ww1-propaganda_3262` | WITH OUR BOYS IN FRANCE [Main] | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3262` | `rec:ocd-ww1-propaganda_3348` |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3308` |
| `rec:ocd-ww1-propaganda_3308` | the WORLD'S GREATEST STORY - EPISODE 1 [Main] | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3348` |

## QC6 — Os mesmos dois objetos podem estabelecer articulações diferentes quando participam de narrativas distintas?

```sparql
PREFIX tnt: <https://example.org/tnt/>

SELECT DISTINCT
  ?objeto1 ?objeto2
  ?narrativa1 ?articulacao1 ?tipo1
  ?narrativa2 ?articulacao2 ?tipo2
WHERE {
  ?articulacao1 a tnt:CuratorialNarrativeArticulation ;
                tnt:occursInNarrative ?narrativa1 ;
                tnt:sourceObject ?objeto1 ;
                tnt:targetObject ?objeto2 ;
                tnt:hasArticulationType ?tipo1 .

  ?articulacao2 a tnt:CuratorialNarrativeArticulation ;
                tnt:occursInNarrative ?narrativa2 ;
                tnt:sourceObject ?origem2 ;
                tnt:targetObject ?destino2 ;
                tnt:hasArticulationType ?tipo2 .

  FILTER (
    (?origem2 = ?objeto1 && ?destino2 = ?objeto2)
    ||
    (?origem2 = ?objeto2 && ?destino2 = ?objeto1)
  )

  FILTER (?tipo1 != ?tipo2)
  FILTER (STR(?narrativa1) < STR(?narrativa2))
}
ORDER BY ?objeto1 ?objeto2 ?narrativa1 ?narrativa2
         ?articulacao1 ?articulacao2 ?tipo1 ?tipo2
```

### Limite da demonstração no protótipo

A QC6 não apresenta resultados porque o protótipo contém apenas o TNT Cinema e Memória da Primeira Guerra Mundial, enquanto a consulta exige comparar articulações entre os mesmos objetos em narrativas distintas. A modelagem permite individualizar cada articulação, associando-a aos objetos participantes, ao tipo e ao contexto narrativo. Entretanto, essa possibilidade não foi demonstrada empiricamente no protótipo; a ausência de resultados decorre do recorte dos dados instanciados, não de uma restrição do modelo.

## QC7 — Quais tipos de articulação narrativo-curatorial são utilizados em uma determinada narrativa?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?tipo ?rotulo
       (COUNT(DISTINCT ?articulacao) AS ?quantidade)
WHERE {
  VALUES ?narrativa { rec:mn_0001 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa ;
               tnt:hasArticulationType ?tipo .

  OPTIONAL {
    ?tipo skos:prefLabel ?rotulo .
  }
}
GROUP BY ?tipo ?rotulo
ORDER BY DESC(?quantidade) ?tipo ?rotulo
```

### Resultado obtido

A consulta retornou nove tipos utilizados no TNT Cinema e Memória da Primeira Guerra Mundial, com as quantidades somando 39 articulações. O resultado distingue os conceitos efetivamente atribuídos às articulações daqueles apenas disponíveis no vocabulário, que possui treze conceitos. Os rótulos preservam os valores em inglês retornados pelo GraphDB. Os valores da coluna `quantidade` são inteiros (`xsd:integer`).

| tipo | rotulo | quantidade |
| --- | --- | --- |
| `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | 15 |
| `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | 10 |
| `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | 5 |
| `tntarticulation:SharedCinematicFormat` | "Shared Cinematic Format"@en | 3 |
| `tntarticulation:AlternativePerspective` | "Alternative Perspective"@en | 2 |
| `tntarticulation:ContentDeepening` | "Content Deepening"@en | 1 |
| `tntarticulation:HistoricalContinuity` | "Historical Continuity"@en | 1 |
| `tntarticulation:SharedLocation` | "Shared Location"@en | 1 |
| `tntarticulation:SharedTheme` | "Shared Theme"@en | 1 |

## QC8 — Quais articulações derivam diretamente de interpretações curatoriais explicitamente identificadas?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX prov: <http://www.w3.org/ns/prov#>

SELECT DISTINCT
  ?articulacao ?origem ?destino
  ?interpretacao ?objetoInterpretado
WHERE {
  VALUES ?narrativa { rec:mn_0001 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa ;
               tnt:sourceObject ?origem ;
               tnt:targetObject ?destino ;
               prov:wasDerivedFrom ?interpretacao .

  ?interpretacao a tnt:CuratorialNarrativeInterpretation ;
                 tnt:interpretationOfNarrative ?narrativa ;
                 tnt:interpretsObject ?objetoInterpretado .

  FILTER (
    ?objetoInterpretado = ?origem
    ||
    ?objetoInterpretado = ?destino
  )
}
ORDER BY ?articulacao ?interpretacao ?objetoInterpretado
         ?origem ?destino
```

### Resultado obtido

A consulta retornou vinte relações de derivação direta entre dez articulações e as interpretações curatoriais que fundamentaram sua elaboração no TNT Cinema e Memória da Primeira Guerra Mundial. Cada articulação recuperada está vinculada às duas interpretações dos objetos participantes. Esses vínculos documentam uma base interpretativa da articulação; não significam que a própria articulação seja o objeto interpretado por uma CNI. Articulações fundamentadas somente em outras fontes não aparecem nesta consulta, sem que isso implique ausência de decisão curatorial.

| articulacao | origem | destino | interpretacao | objetoInterpretado |
| --- | --- | --- | --- | --- |
| `rec:cna_0011` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` |
| `rec:cna_0011` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | `rec:ocd-ww1-propaganda_2524` |
| `rec:cna_0012` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` |
| `rec:cna_0012` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | `rec:ocd-ww1-propaganda_2524` |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | `rec:ocd-ww1-propaganda_2524` |
| `rec:cna_0015` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `rec:cni_0006` | `rec:ocd-ww1-propaganda_2532` |
| `rec:cna_0015` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `rec:cni_0008` | `rec:ocd-ww1-propaganda_2585` |
| `rec:cna_0016` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` |
| `rec:cna_0016` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0010` | `rec:ocd-ww1-propaganda_3348` |
| `rec:cna_0017` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_0057` | `rec:cni_0002` | `rec:ocd-ww1-propaganda_0057` |
| `rec:cna_0017` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_0057` | `rec:cni_0010` | `rec:ocd-ww1-propaganda_3348` |
| `rec:cna_0018` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3308` | `rec:cni_0003` | `rec:ocd-ww1-propaganda_3308` |
| `rec:cna_0018` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3308` | `rec:cni_0010` | `rec:ocd-ww1-propaganda_3348` |
| `rec:cna_0019` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | `rec:ocd-ww1-propaganda_2524` |
| `rec:cna_0019` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0010` | `rec:ocd-ww1-propaganda_3348` |
| `rec:cna_0020` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3262` | `rec:cni_0009` | `rec:ocd-ww1-propaganda_3262` |
| `rec:cna_0020` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3262` | `rec:cni_0010` | `rec:ocd-ww1-propaganda_3348` |
| `rec:cna_0021` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2561` | `rec:cni_0010` | `rec:ocd-ww1-propaganda_3348` |
| `rec:cna_0021` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2561` | `rec:cni_0011` | `rec:ocd-ww1-propaganda_2561` |

## QC9 — Qual justificativa curatorial explicita o significado de determinada articulação entre dois objetos culturais?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT DISTINCT
  ?articulacao ?origem ?destino ?tipo ?rotulo ?justificativa
WHERE {
  VALUES ?narrativa { rec:mn_0001 }
  VALUES ?articulacao { rec:cna_0013 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa ;
               tnt:sourceObject ?origem ;
               tnt:targetObject ?destino ;
               tnt:hasArticulationType ?tipo ;
               tnt:curatorialRationale ?justificativa .

  OPTIONAL {
    ?tipo skos:prefLabel ?rotulo .
  }
}
ORDER BY ?articulacao ?origem ?destino ?tipo ?rotulo ?justificativa
```

### Resultado obtido

A consulta retornou uma linha referente à articulação `rec:cna_0013`, classificada como aprofundamento de conteúdo entre LEST WE FORGET [Main] e Blockade... und U-Boot-Krieg. A justificativa está registrada na própria articulação por `tnt:curatorialRationale`, distinguindo-se dos textos das interpretações curatoriais e das relações de proveniência.

| articulacao | origem | destino | tipo | rotulo | justificativa |
| --- | --- | --- | --- | --- | --- |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:ContentDeepening` | "Content Deepening"@en | "A interpretação de "Blockade... und U-Boot-Krieg" aprofunda o conteúdo introduzido na interpretação de "LEST WE FORGET" ao desenvolver as regras, fases e datas da guerra submarina. Essa retomada amplia a compreensão do contexto em que ocorreu o naufrágio do Lusitania, sem afirmar que o filme alemão trate diretamente desse acontecimento."@pt |

## QC10 — Quem é responsável por determinada interpretação curatorial e em quais fontes ou evidências ela se fundamenta?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX prov: <http://www.w3.org/ns/prov#>

SELECT DISTINCT ?interpretacao ?objeto ?autor ?fonte
WHERE {
  VALUES ?narrativa { rec:mn_0001 }
  VALUES ?interpretacao { rec:cni_0001 }

  ?interpretacao a tnt:CuratorialNarrativeInterpretation ;
                 tnt:interpretationOfNarrative ?narrativa .

  OPTIONAL {
    ?interpretacao tnt:interpretsObject ?objeto .
  }
  OPTIONAL {
    ?interpretacao prov:wasAttributedTo ?autor .
  }
  OPTIONAL {
    ?interpretacao prov:wasDerivedFrom ?fonte .
  }
}
ORDER BY ?autor ?fonte ?objeto
```

### Resultado obtido

A consulta retornou oito linhas para a interpretação de LEST WE FORGET [Main] (`rec:cni_0001`), com o mesmo objeto interpretado e o responsável anônimo `rec:curador_001`. As fontes compreendem o registro da Europeana, a realização digital observada e seis documentos externos. A autoria é registrada por `prov:wasAttributedTo`; as fontes, por `prov:wasDerivedFrom`. A documentação dessas relações permite recuperar a proveniência registrada, sem constituir, por si só, uma validação dos argumentos curatoriais.

| interpretacao | objeto | autor | fonte |
| --- | --- | --- | --- |
| `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:curador_001` | <http://paginapessoal.utfpr.edu.br/cfernandes/linguagem-visual-2/textos/historia-do-cinema-mundial.pdf> |
| `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:curador_001` | `rec:mr_wwi_propaganda_3387` |
| `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:curador_001` | <https://guides.loc.gov/lusitania> |
| `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:curador_001` | <https://history.state.gov/historicaldocuments/frus1915Supp/d603> |
| `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:curador_001` | <https://history.state.gov/historicaldocuments/frus1915Supp/persons#p_FW1> |
| `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:curador_001` | <https://www.europeana.eu/item/08622/IWM_655a> |
| `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:curador_001` | <https://www.loc.gov/item/today-in-history/may-07/> |
| `rec:cni_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:curador_001` | <https://www.revistaatalante.com/index.php/atalante/article/view/300> |

## QC11 — Quais são as datas de criação das interpretações curatoriais de determinada narrativa?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT DISTINCT
  ?interpretacao ?ordem ?objeto ?dataCriacao ?tipoDaData
WHERE {
  VALUES ?narrativa { rec:mn_0001 }

  ?interpretacao a tnt:CuratorialNarrativeInterpretation ;
                 tnt:interpretationOfNarrative ?narrativa .

  OPTIONAL {
    ?interpretacao tnt:narrativeOrder ?ordem .
  }
  OPTIONAL {
    ?interpretacao tnt:interpretsObject ?objeto .
  }
  OPTIONAL {
    ?interpretacao dcterms:created ?dataCriacao .
    BIND (DATATYPE(?dataCriacao) AS ?tipoDaData)
  }
}
ORDER BY ?ordem ?interpretacao ?objeto ?dataCriacao
```

### Resultado obtido

A consulta retornou onze interpretações do TNT Cinema e Memória da Primeira Guerra Mundial, com datas de criação entre 22 e 29 de setembro de 2026. Todas as datas estão registradas como `xsd:date`; as posições de apresentação, como `xsd:positiveInteger`. As datas referem-se à criação das interpretações curatoriais, não à datação dos objetos culturais. Na tabela, os valores de `ordem` são apresentados como números e os de `dataCriacao` no formato lexical retornado, com o tipo de cada data explicitado em `tipoDaData`. O prefixo `xsd:` abrevia `http://www.w3.org/2001/XMLSchema#`.

| interpretacao | ordem | objeto | dataCriacao | tipoDaData |
| --- | --- | --- | --- | --- |
| `rec:cni_0001` | 1 | `rec:ocd-ww1-propaganda_3387` | 2026-09-22 | `xsd:date` |
| `rec:cni_0002` | 2 | `rec:ocd-ww1-propaganda_0057` | 2026-09-22 | `xsd:date` |
| `rec:cni_0003` | 3 | `rec:ocd-ww1-propaganda_3308` | 2026-09-23 | `xsd:date` |
| `rec:cni_0004` | 4 | `rec:ocd-ww1-propaganda_2663` | 2026-09-23 | `xsd:date` |
| `rec:cni_0005` | 5 | `rec:ocd-ww1-propaganda_2524` | 2026-09-24 | `xsd:date` |
| `rec:cni_0006` | 6 | `rec:ocd-ww1-propaganda_2532` | 2026-09-25 | `xsd:date` |
| `rec:cni_0007` | 7 | `rec:ocd-ww1-propaganda_2664` | 2026-09-25 | `xsd:date` |
| `rec:cni_0008` | 8 | `rec:ocd-ww1-propaganda_2585` | 2026-09-26 | `xsd:date` |
| `rec:cni_0009` | 9 | `rec:ocd-ww1-propaganda_3262` | 2026-09-28 | `xsd:date` |
| `rec:cni_0010` | 10 | `rec:ocd-ww1-propaganda_3348` | 2026-09-29 | `xsd:date` |
| `rec:cni_0011` | 11 | `rec:ocd-ww1-propaganda_2561` | 2026-09-29 | `xsd:date` |

## QC12 — Quem é responsável por cada articulação narrativo-curatorial, quando ela foi criada e de quais entidades deriva diretamente?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX prov: <http://www.w3.org/ns/prov#>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT DISTINCT
  ?articulacao ?origem ?destino ?tipo
  ?autor ?dataCriacao ?fonteDireta
WHERE {
  VALUES ?narrativa { rec:mn_0001 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa .

  OPTIONAL { ?articulacao tnt:sourceObject ?origem . }
  OPTIONAL { ?articulacao tnt:targetObject ?destino . }
  OPTIONAL { ?articulacao tnt:hasArticulationType ?tipo . }
  OPTIONAL { ?articulacao prov:wasAttributedTo ?autor . }
  OPTIONAL { ?articulacao dcterms:created ?dataCriacao . }
  OPTIONAL { ?articulacao prov:wasDerivedFrom ?fonteDireta . }
}
ORDER BY ?articulacao ?autor ?dataCriacao ?fonteDireta
         ?origem ?destino ?tipo
```

### Resultado obtido

A consulta retornou 120 linhas envolvendo as 39 articulações do TNT Cinema e Memória da Primeira Guerra Mundial. Todas estão atribuídas ao responsável anônimo `rec:curador_001`, com data de criação de 20 de outubro de 2026, registrada como `xsd:date`. Cada linha apresenta uma fonte direta de uma articulação; portanto, as 120 linhas não representam 120 articulações nem necessariamente 120 fontes distintas. As fontes diretas incluem registros da Europeana, realizações digitais e interpretações curatoriais. Quando uma CNI é indicada como fonte, esta consulta não percorre as fontes utilizadas na elaboração dessa interpretação.

| articulacao | origem | destino | tipo | autor | dataCriacao | fonteDireta |
| --- | --- | --- | --- | --- | --- | --- |
| `rec:cna_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_0057` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08604/_filmportal_de_node_1224943> |
| `rec:cna_0001` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_0057` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_655a> |
| `rec:cna_0002` | `rec:ocd-ww1-propaganda_0057` | `rec:ocd-ww1-propaganda_3308` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08604/_filmportal_de_node_1224943> |
| `rec:cna_0002` | `rec:ocd-ww1-propaganda_0057` | `rec:ocd-ww1-propaganda_3308` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_420_01_2> |
| `rec:cna_0003` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2663` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_420_01_2> |
| `rec:cna_0003` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2663` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275131> |
| `rec:cna_0004` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08614/cat7994> |
| `rec:cna_0004` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275131> |
| `rec:cna_0005` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_2532` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08614/cat7994> |
| `rec:cna_0005` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_2532` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/12994> |
| `rec:cna_0006` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/12994> |
| `rec:cna_0006` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275144> |
| `rec:cna_0007` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/13076> |
| `rec:cna_0007` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275144> |
| `rec:cna_0008` | `rec:ocd-ww1-propaganda_2585` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_1079> |
| `rec:cna_0008` | `rec:ocd-ww1-propaganda_2585` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/13076> |
| `rec:cna_0009` | `rec:ocd-ww1-propaganda_3262` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_1079> |
| `rec:cna_0009` | `rec:ocd-ww1-propaganda_3262` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_484> |
| `rec:cna_0010` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_484> |
| `rec:cna_0010` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:ChronologicalSequence` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08641/1037479000000476499> |
| `rec:cna_0011` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedTheme` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0001` |
| `rec:cna_0011` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedTheme` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0005` |
| `rec:cna_0011` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedTheme` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0011` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedTheme` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3387` |
| `rec:cna_0012` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:AlternativePerspective` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0001` |
| `rec:cna_0012` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:AlternativePerspective` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0005` |
| `rec:cna_0012` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:AlternativePerspective` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0012` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:AlternativePerspective` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3387` |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:ContentDeepening` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0001` |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:ContentDeepening` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0005` |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:ContentDeepening` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:ContentDeepening` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3387` |
| `rec:cna_0014` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:SharedLocation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/12994> |
| `rec:cna_0014` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:SharedLocation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/13076> |
| `rec:cna_0015` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:AlternativePerspective` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0006` |
| `rec:cna_0015` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:AlternativePerspective` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0008` |
| `rec:cna_0016` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3387` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0001` |
| `rec:cna_0016` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3387` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0010` |
| `rec:cna_0017` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_0057` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0002` |
| `rec:cna_0017` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_0057` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0010` |
| `rec:cna_0018` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3308` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0003` |
| `rec:cna_0018` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3308` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0010` |
| `rec:cna_0019` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0005` |
| `rec:cna_0019` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0010` |
| `rec:cna_0020` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0009` |
| `rec:cna_0020` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:HistoricalRecapitulation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0010` |
| `rec:cna_0021` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:HistoricalContinuity` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0010` |
| `rec:cna_0021` | `rec:ocd-ww1-propaganda_3348` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:HistoricalContinuity` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:cni_0011` |
| `rec:cna_0022` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2663` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2663` |
| `rec:cna_0022` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2663` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3308` |
| `rec:cna_0022` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2663` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_420_01_2> |
| `rec:cna_0022` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2663` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275131> |
| `rec:cna_0023` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0023` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3308` |
| `rec:cna_0023` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08614/cat7994> |
| `rec:cna_0023` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_420_01_2> |
| `rec:cna_0024` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2664` |
| `rec:cna_0024` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3308` |
| `rec:cna_0024` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_420_01_2> |
| `rec:cna_0024` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275144> |
| `rec:cna_0025` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3262` |
| `rec:cna_0025` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3308` |
| `rec:cna_0025` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_1079> |
| `rec:cna_0025` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_420_01_2> |
| `rec:cna_0026` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3308` |
| `rec:cna_0026` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3348` |
| `rec:cna_0026` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_420_01_2> |
| `rec:cna_0026` | `rec:ocd-ww1-propaganda_3308` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_484> |
| `rec:cna_0027` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0027` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2663` |
| `rec:cna_0027` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08614/cat7994> |
| `rec:cna_0027` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2524` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275131> |
| `rec:cna_0028` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2663` |
| `rec:cna_0028` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2664` |
| `rec:cna_0028` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275131> |
| `rec:cna_0028` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275144> |
| `rec:cna_0029` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2663` |
| `rec:cna_0029` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3262` |
| `rec:cna_0029` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_1079> |
| `rec:cna_0029` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275131> |
| `rec:cna_0030` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2663` |
| `rec:cna_0030` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3348` |
| `rec:cna_0030` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_484> |
| `rec:cna_0030` | `rec:ocd-ww1-propaganda_2663` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275131> |
| `rec:cna_0031` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0031` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2664` |
| `rec:cna_0031` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08614/cat7994> |
| `rec:cna_0031` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_2664` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275144> |
| `rec:cna_0032` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0032` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3262` |
| `rec:cna_0032` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08614/cat7994> |
| `rec:cna_0032` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_1079> |
| `rec:cna_0033` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0033` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3348` |
| `rec:cna_0033` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08614/cat7994> |
| `rec:cna_0033` | `rec:ocd-ww1-propaganda_2524` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_484> |
| `rec:cna_0034` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2664` |
| `rec:cna_0034` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3262` |
| `rec:cna_0034` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_1079> |
| `rec:cna_0034` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3262` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275144> |
| `rec:cna_0035` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2664` |
| `rec:cna_0035` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3348` |
| `rec:cna_0035` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_484> |
| `rec:cna_0035` | `rec:ocd-ww1-propaganda_2664` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08630/1037479000000275144> |
| `rec:cna_0036` | `rec:ocd-ww1-propaganda_3262` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3262` |
| `rec:cna_0036` | `rec:ocd-ww1-propaganda_3262` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_3348` |
| `rec:cna_0036` | `rec:ocd-ww1-propaganda_3262` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_1079> |
| `rec:cna_0036` | `rec:ocd-ww1-propaganda_3262` | `rec:ocd-ww1-propaganda_3348` | `tntarticulation:SharedContentRepresentation` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08622/IWM_484> |
| `rec:cna_0037` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2532` |
| `rec:cna_0037` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2585` |
| `rec:cna_0037` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/12994> |
| `rec:cna_0037` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2585` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/13076> |
| `rec:cna_0038` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2532` |
| `rec:cna_0038` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2561` |
| `rec:cna_0038` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/12994> |
| `rec:cna_0038` | `rec:ocd-ww1-propaganda_2532` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08641/1037479000000476499> |
| `rec:cna_0039` | `rec:ocd-ww1-propaganda_2585` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2561` |
| `rec:cna_0039` | `rec:ocd-ww1-propaganda_2585` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | `rec:mr_wwi_propaganda_2585` |
| `rec:cna_0039` | `rec:ocd-ww1-propaganda_2585` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08623/13076> |
| `rec:cna_0039` | `rec:ocd-ww1-propaganda_2585` | `rec:ocd-ww1-propaganda_2561` | `tntarticulation:SharedCinematicFormat` | `rec:curador_001` | `"2026-10-20"^^xsd:date` | <https://www.europeana.eu/item/08641/1037479000000476499> |

## QC13 — Quais fontes fundamentam as interpretações curatoriais explicitamente utilizadas na elaboração de determinada articulação?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX prov: <http://www.w3.org/ns/prov#>

SELECT DISTINCT ?articulacao ?objeto ?interpretacao ?fonte
WHERE {
  VALUES ?narrativa { rec:mn_0001 }
  VALUES ?articulacao { rec:cna_0013 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa ;
               tnt:sourceObject ?origem ;
               tnt:targetObject ?destino ;
               prov:wasDerivedFrom ?interpretacao .

  ?interpretacao a tnt:CuratorialNarrativeInterpretation ;
                 tnt:interpretsObject ?objeto ;
                 tnt:interpretationOfNarrative ?narrativa .

  FILTER (?objeto = ?origem || ?objeto = ?destino)

  OPTIONAL {
    ?interpretacao prov:wasDerivedFrom ?fonte .
  }
}
ORDER BY ?objeto ?interpretacao ?fonte ?articulacao
```

### Resultado obtido

A consulta retornou dezessete linhas para `rec:cna_0013`: nove fontes da interpretação de Blockade... und U-Boot-Krieg (`rec:cni_0005`) e oito da interpretação de LEST WE FORGET [Main] (`rec:cni_0001`). O percurso articulação → interpretações → fontes recupera a fundamentação das CNI explicitamente utilizadas na elaboração da articulação. Não pressupõe que cada fonte dessas interpretações tenha fundamentado diretamente a articulação ou cada afirmação de sua justificativa, nem transforma essas fontes em derivações diretas da CNA.

| articulacao | objeto | interpretacao | fonte |
| --- | --- | --- | --- |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | `rec:mr_wwi_propaganda_2524` |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | <https://guides.loc.gov/chronicling-america-lusitania-sinking> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | <https://maritime-spatial-planning.ec.europa.eu/sea-basins/north-sea> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | <https://www.dhm.de/lemo/bestand/objekt/kartoffelkarte-1917> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | <https://www.dhm.de/lemo/kapitel/erster-weltkrieg/alltagsleben/lebensmittelrationierung> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | <https://www.europeana.eu/item/08614/cat7994> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | <https://www.loc.gov/collections/world-war-i-rotogravures/articles-and-essays/the-lusitania-disaster/> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | <https://www.loc.gov/resource/g5722c.ct004282/> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_2524` | `rec:cni_0005` | <https://www.rmg.co.uk/collections/objects/rmgc-object-114092> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | <http://paginapessoal.utfpr.edu.br/cfernandes/linguagem-visual-2/textos/historia-do-cinema-mundial.pdf> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | `rec:mr_wwi_propaganda_3387` |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | <https://guides.loc.gov/lusitania> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | <https://history.state.gov/historicaldocuments/frus1915Supp/d603> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | <https://history.state.gov/historicaldocuments/frus1915Supp/persons#p_FW1> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | <https://www.europeana.eu/item/08622/IWM_655a> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | <https://www.loc.gov/item/today-in-history/may-07/> |
| `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | `rec:cni_0001` | <https://www.revistaatalante.com/index.php/atalante/article/view/300> |

## QC14 — Como a estrutura das articulações entre objetos culturais pode ser recuperada semanticamente, considerando seus participantes, tipos e contexto narrativo, sem depender exclusivamente da leitura dos textos curatoriais?

```sparql
PREFIX rec: <https://example.org/tnt/resource/>
PREFIX tnt: <https://example.org/tnt/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT DISTINCT
  ?narrativa ?articulacao
  ?origem ?tituloOrigem
  ?tipo ?rotulo
  ?destino ?tituloDestino
WHERE {
  VALUES ?narrativa { rec:mn_0001 }

  ?articulacao a tnt:CuratorialNarrativeArticulation ;
               tnt:occursInNarrative ?narrativa ;
               tnt:sourceObject ?origem ;
               tnt:targetObject ?destino ;
               tnt:hasArticulationType ?tipo .

  OPTIONAL { ?origem tnt:title ?tituloOrigem . }
  OPTIONAL { ?destino tnt:title ?tituloDestino . }
  OPTIONAL { ?tipo skos:prefLabel ?rotulo . }
}
ORDER BY ?tipo ?articulacao ?origem ?destino
         ?tituloOrigem ?tituloDestino ?rotulo ?narrativa
```

### Resultado obtido

A consulta retornou as 39 articulações do TNT Cinema e Memória da Primeira Guerra Mundial, identificando o contexto narrativo, cada articulação, seus objetos de origem e destino e o tipo atribuído. Esses elementos foram recuperados sem consultar os textos das interpretações ou as justificativas das articulações. O resultado evidencia a possibilidade de consultar a estrutura das articulações; os textos continuam necessários para compreender sua fundamentação e suas nuances interpretativas.

| narrativa | articulacao | origem | tituloOrigem | tipo | rotulo | destino | tituloDestino |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `rec:mn_0001` | `rec:cna_0012` | `rec:ocd-ww1-propaganda_3387` | "LEST WE FORGET [Main]" | `tntarticulation:AlternativePerspective` | "Alternative Perspective"@en | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" |
| `rec:mn_0001` | `rec:cna_0015` | `rec:ocd-ww1-propaganda_2532` | "Inhuldiging van standbeeld gn. Jacques" | `tntarticulation:AlternativePerspective` | "Alternative Perspective"@en | `rec:ocd-ww1-propaganda_2585` | "PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN" |
| `rec:mn_0001` | `rec:cna_0001` | `rec:ocd-ww1-propaganda_3387` | "LEST WE FORGET [Main]" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_0057` | "Les Fêtes de la Victoire" |
| `rec:mn_0001` | `rec:cna_0002` | `rec:ocd-ww1-propaganda_0057` | "Les Fêtes de la Victoire" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_3308` | "the WORLD'S GREATEST STORY - EPISODE 1 [Main]" |
| `rec:mn_0001` | `rec:cna_0003` | `rec:ocd-ww1-propaganda_3308` | "the WORLD'S GREATEST STORY - EPISODE 1 [Main]" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_2663` | "Datorie si sacrificiu" |
| `rec:mn_0001` | `rec:cna_0004` | `rec:ocd-ww1-propaganda_2663` | "Datorie si sacrificiu" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" |
| `rec:mn_0001` | `rec:cna_0005` | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_2532` | "Inhuldiging van standbeeld gn. Jacques" |
| `rec:mn_0001` | `rec:cna_0006` | `rec:ocd-ww1-propaganda_2532` | "Inhuldiging van standbeeld gn. Jacques" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_2664` | "Ecaterina Teodoroiu" |
| `rec:mn_0001` | `rec:cna_0007` | `rec:ocd-ww1-propaganda_2664` | "Ecaterina Teodoroiu" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_2585` | "PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN" |
| `rec:mn_0001` | `rec:cna_0008` | `rec:ocd-ww1-propaganda_2585` | "PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_3262` | "WITH OUR BOYS IN FRANCE [Main]" |
| `rec:mn_0001` | `rec:cna_0009` | `rec:ocd-ww1-propaganda_3262` | "WITH OUR BOYS IN FRANCE [Main]" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" |
| `rec:mn_0001` | `rec:cna_0010` | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" | `tntarticulation:ChronologicalSequence` | "Chronological Sequence"@en | `rec:ocd-ww1-propaganda_2561` | "INDEPENDENCIA (sic) TXECOSLOVACA, LA" |
| `rec:mn_0001` | `rec:cna_0013` | `rec:ocd-ww1-propaganda_3387` | "LEST WE FORGET [Main]" | `tntarticulation:ContentDeepening` | "Content Deepening"@en | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" |
| `rec:mn_0001` | `rec:cna_0021` | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" | `tntarticulation:HistoricalContinuity` | "Historical Continuity"@en | `rec:ocd-ww1-propaganda_2561` | "INDEPENDENCIA (sic) TXECOSLOVACA, LA" |
| `rec:mn_0001` | `rec:cna_0016` | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_3387` | "LEST WE FORGET [Main]" |
| `rec:mn_0001` | `rec:cna_0017` | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_0057` | "Les Fêtes de la Victoire" |
| `rec:mn_0001` | `rec:cna_0018` | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_3308` | "the WORLD'S GREATEST STORY - EPISODE 1 [Main]" |
| `rec:mn_0001` | `rec:cna_0019` | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" |
| `rec:mn_0001` | `rec:cna_0020` | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" | `tntarticulation:HistoricalRecapitulation` | "Historical Recapitulation"@en | `rec:ocd-ww1-propaganda_3262` | "WITH OUR BOYS IN FRANCE [Main]" |
| `rec:mn_0001` | `rec:cna_0037` | `rec:ocd-ww1-propaganda_2532` | "Inhuldiging van standbeeld gn. Jacques" | `tntarticulation:SharedCinematicFormat` | "Shared Cinematic Format"@en | `rec:ocd-ww1-propaganda_2585` | "PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN" |
| `rec:mn_0001` | `rec:cna_0038` | `rec:ocd-ww1-propaganda_2532` | "Inhuldiging van standbeeld gn. Jacques" | `tntarticulation:SharedCinematicFormat` | "Shared Cinematic Format"@en | `rec:ocd-ww1-propaganda_2561` | "INDEPENDENCIA (sic) TXECOSLOVACA, LA" |
| `rec:mn_0001` | `rec:cna_0039` | `rec:ocd-ww1-propaganda_2585` | "PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN" | `tntarticulation:SharedCinematicFormat` | "Shared Cinematic Format"@en | `rec:ocd-ww1-propaganda_2561` | "INDEPENDENCIA (sic) TXECOSLOVACA, LA" |
| `rec:mn_0001` | `rec:cna_0022` | `rec:ocd-ww1-propaganda_3308` | "the WORLD'S GREATEST STORY - EPISODE 1 [Main]" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2663` | "Datorie si sacrificiu" |
| `rec:mn_0001` | `rec:cna_0023` | `rec:ocd-ww1-propaganda_3308` | "the WORLD'S GREATEST STORY - EPISODE 1 [Main]" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" |
| `rec:mn_0001` | `rec:cna_0024` | `rec:ocd-ww1-propaganda_3308` | "the WORLD'S GREATEST STORY - EPISODE 1 [Main]" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2664` | "Ecaterina Teodoroiu" |
| `rec:mn_0001` | `rec:cna_0025` | `rec:ocd-ww1-propaganda_3308` | "the WORLD'S GREATEST STORY - EPISODE 1 [Main]" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3262` | "WITH OUR BOYS IN FRANCE [Main]" |
| `rec:mn_0001` | `rec:cna_0026` | `rec:ocd-ww1-propaganda_3308` | "the WORLD'S GREATEST STORY - EPISODE 1 [Main]" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" |
| `rec:mn_0001` | `rec:cna_0027` | `rec:ocd-ww1-propaganda_2663` | "Datorie si sacrificiu" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" |
| `rec:mn_0001` | `rec:cna_0028` | `rec:ocd-ww1-propaganda_2663` | "Datorie si sacrificiu" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2664` | "Ecaterina Teodoroiu" |
| `rec:mn_0001` | `rec:cna_0029` | `rec:ocd-ww1-propaganda_2663` | "Datorie si sacrificiu" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3262` | "WITH OUR BOYS IN FRANCE [Main]" |
| `rec:mn_0001` | `rec:cna_0030` | `rec:ocd-ww1-propaganda_2663` | "Datorie si sacrificiu" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" |
| `rec:mn_0001` | `rec:cna_0031` | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_2664` | "Ecaterina Teodoroiu" |
| `rec:mn_0001` | `rec:cna_0032` | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3262` | "WITH OUR BOYS IN FRANCE [Main]" |
| `rec:mn_0001` | `rec:cna_0033` | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" |
| `rec:mn_0001` | `rec:cna_0034` | `rec:ocd-ww1-propaganda_2664` | "Ecaterina Teodoroiu" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3262` | "WITH OUR BOYS IN FRANCE [Main]" |
| `rec:mn_0001` | `rec:cna_0035` | `rec:ocd-ww1-propaganda_2664` | "Ecaterina Teodoroiu" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" |
| `rec:mn_0001` | `rec:cna_0036` | `rec:ocd-ww1-propaganda_3262` | "WITH OUR BOYS IN FRANCE [Main]" | `tntarticulation:SharedContentRepresentation` | "Shared Content Representation"@en | `rec:ocd-ww1-propaganda_3348` | "the FIRST WORLD WAR [Main]" |
| `rec:mn_0001` | `rec:cna_0014` | `rec:ocd-ww1-propaganda_2532` | "Inhuldiging van standbeeld gn. Jacques" | `tntarticulation:SharedLocation` | "Shared Location"@en | `rec:ocd-ww1-propaganda_2585` | "PATHÉ JOURNAL - 1932 - DIXMUDE - DIKSMUIDEN" |
| `rec:mn_0001` | `rec:cna_0011` | `rec:ocd-ww1-propaganda_3387` | "LEST WE FORGET [Main]" | `tntarticulation:SharedTheme` | "Shared Theme"@en | `rec:ocd-ww1-propaganda_2524` | "Blockade... und U-Boot-Krieg" |
