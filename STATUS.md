# Estado do projecto — Sofia LLM Corpus

Última actualização: 2026-12-16

## Estado geral

Projecto iniciado. A estrutura documental e de dados foi criada; ainda não existem corpora processados neste projecto. A actividade actual é a identificação, investigação e registo de fontes.

## Fontes

| Código | Fonte | Estado | Próxima etapa |
|---|---|---|---|
| CO-001 | EuroWeb-2512 | em análise | Confirmar licença e metadados; caracterizar o subconjunto `pt`; avaliar PT-PT/PT-BR e qualidade numa amostra. |
| CO-002 | GigaVerbo-v2 | em análise | Fixar a revisão; analisar proveniência/licenças por fonte; quantificar PT-PT/PT-BR e avaliar subconjuntos e duplicação com fontes já inventariadas. |
| CO-003 | CulturaX | em análise | Aceitar/confirmar condições de acesso; auditar termos mC4/OSCAR; caracterizar PT-PT/PT-BR e medir sobreposição com GigaVerbo-v2 e outras fontes. |
| CO-004 | CrawlPT (dedup) | em análise | Fixar a revisão; confirmar licenças de brWaC, CC-100 e OSCAR-2301; caracterizar variante e sobreposição entre componentes/fontes. |
| CO-005 | HPLT 2.0 cleaned | em análise | Fixar revisão e inventário dos Parquet; confirmar esquema e métricas do subconjunto `por_Latn`; caracterizar PT-PT/PT-BR, licenças das fontes web e sobreposição com CO-001–CO-004. |
| CO-006 | HPLT 3.0 | em análise | Fixar revisão do catálogo e dos mapas; auditar `por_Latn` por bins WDS, confirmar metadados, variante PT-PT/PT-BR e direitos das fontes web; medir sobreposição com CO-001–CO-005. |
| CO-007 | FineWeb-2 | em análise | Fixar a revisão 2.1.1; confirmar ficheiros e splits de `por_Latn`; caracterizar PT-PT/PT-BR, avaliar metadados de deduplicação/qualidade e medir sobreposição com CO-001–CO-006, em especial GigaVerbo-v2. |
| CO-008 | FineWiki | em análise | Fixar revisão e ficheiros `ptwiki`; caracterizar PT-PT/PT-BR, validar estrutura/conteúdo enciclopédico e auditar licença e sobreposição com Wikipedia incluída em CO-001–CO-007. |
| CO-009 | FinePDFs | em análise | Fixar revisão e Parquet de `por_Latn`; avaliar extracção PDF/OCR, scores por página/documento, variante PT-PT/PT-BR e sobreposição com fontes web e PDF já inventariadas. |
| CO-010 | Arquivo.pt | em análise | Seleccionar colecções/crawls; confirmar acesso bulk e condições de utilização; inventariar CDXJ/WARC, caracterizar variante PT-PT/PT-BR e avaliar o pipeline `arquivo-pt` já explorado. |
| CO-011 | Internet Archive — Wayback Machine | em análise | Delimitar domínios/colecções e períodos; avaliar acesso CDX e disponibilidade de WARC; caracterizar PT-PT/PT-BR, direitos de conteúdos e sobreposição com Arquivo.pt e crawls já inventariados. |
| CO-012 | Common Crawl | em análise | Seleccionar crawls e estratégia de consulta ao URL Index; quantificar páginas portuguesas por crawl, validar WARC/WAT/WET e classificar PT-PT/PT-BR; auditar direitos e medir sobreposição com CO-001–CO-011. |
| CO-013 | CorEGe-PT | em análise | Fixar revisão e esquema Parquet; auditar licença CC BY-NC-SA 4.0 face aos direitos individuais dos documentos; validar etiquetas PT-PT, confiança, qualidade Docling, conteúdo académico e sobreposição com repositórios institucionais/agregadores. |
| CO-014 | CETEMPúblico | em análise | Fixar versão (1.7 distribuível vs. corpus AC/DC 2.0), esclarecer autorização para treino e derivados de modelos, preservar estrutura/anotações e medir duplicação com CHAVE e outras fontes jornalísticas. |
| CO-015 | Repositório Aberto da Universidade Aberta | em análise | Inventariar comunidades/colecções e testar metadados/interoperabilidade; seleccionar itens em português com acesso e licença adequados; caracterizar PT-PT e auditar direitos por documento antes de qualquer aquisição. |
| CO-016 | ParlamentoPT (PORTULAN) | em análise | Fixar revisão e esquema HF; confirmar âmbito cronológico e licença aplicável; auditar OCR/géneros documentais e medir sobreposição com PTPARL, PTPARL-D, ParlaIbero-PT e Democria_IA. |
| CO-017 | ParlaMint-PT | em análise | Fixar release v5.0 e ficheiros/checksums; confirmar esquema TEI e estatísticas PT; preservar metadados/anotações e medir sobreposição com ParlamentoPT (CO-016) e outros corpora parlamentares. |
| CO-018 | PTPARL-D | em análise | Confirmar acesso e licença com os responsáveis; verificar se o depósito ACNCA de 2025 corresponde à versão do artigo; obter esquema/contagens e medir sobreposição com CO-016, CO-017, PTPARL e POPaD. |
| CO-019 | Diário da República (INCM) | em análise | Delimitar séries/períodos e tipos de acto; confirmar condições de acesso automatizado/bulk e reutilização para pré-treino; testar ELI, HTML/PDF, estrutura jurídica, OCR e dados pessoais; medir sobreposição com corpora parlamentares e crawls web. |
| CO-020 | Europarl | em análise | Fixar Europarl v7 e revisões OPUS/HF/PORTULAN; resolver discrepância de contagens e licença; auditar PT-PT, alinhamento, traduções, metadados de orador e duplicados. |
| CO-021 | EUR-Lex | em análise | Delimitar tipos documentais e períodos; inventariar Cellar/CELEX/ELI; avaliar Data Dump e Formex; confirmar direitos por tipo/documento; auditar PT-PT, estrutura jurídica, versões e sobreposição com DRE. |
| CO-022 | DGT Translation Memory (DGT-TM) | em análise | Fixar release e volumes (2024/2025); reconciliar estatísticas PT e contagem EN–PT; auditar TMX, pré-processamento, alinhamento por release, PT-PT, NumDoc e sobreposição com EUR-Lex/JRC-Acquis. |
| CO-023 | Bases Jurídico-Documentais (DGSI/IGFEJ) — acórdãos | em análise | Delimitar tribunais e períodos; confirmar acesso automatizado/bulk e reutilização com IGFEJ; auditar selecção, HTML, metadados, pseudonimização/dados pessoais, ECLI e sobreposição com CSM, Tribunal Constitucional, DRE e corpora jurídicos. |
| CO-024 | Biblioteca Nacional Digital (BND) — BNP | em análise | Inventariar colecções e tipologias; obter metadados e amostra de PURLs/METS; confirmar direitos obra a obra, formatos e acesso bulk; avaliar OCR, qualidade textual, PT-PT e sobreposição com FineWiki, repositórios e outras bibliotecas digitais. |
| CO-025 | PleIAs Portuguese-PD | em análise | Fixar revisão e checksums dos sete Parquet; resolver incompatibilidade de esquema do viewer; auditar idioma/variante histórica, OCR, direitos por obra e sobreposição com bibliotecas digitais/arquivos. |

| CO-026 | Bibliotrónica Portuguesa | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-027 | NOBRE — Novas OBRas publicadas na Europa | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-028 | Vercial | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-029 | DiaCLAV | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-030 | Hemeroteca Digital de Lisboa | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-031 | Ciência Viva — corpus AC/DC | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-032 | Natura/Minho | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-033 | Avante! | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-034 | LeMe-PT | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-035 | CORDIAL-SIN | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-036 | P'lo Norte | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-037 | Mariano Gago (JMG) | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-038 | FrasesPP | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-039 | CRPC — Corpus de Referência do Português Contemporâneo | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-040 | Literateca | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-041 | CINTIL | em análise | Confirmar identidade, versão, dimensão, variante, direitos e método de acesso; avaliar sobreposição antes de qualquer recolha. |
| CO-042 | CINTIL TreeBank | em análise | Fixar versão, esquema sintáctico e licença MS-NC-NoReD-ND; esclarecer por escrito a compatibilidade com pré-treino e derivados; confirmar variante e sobreposição com CINTIL/CRPC. |
| CO-043 | Biblioteca Digital Camões | em análise | Inventariar edições e metadados; separar domínio público de edições protegidas; confirmar direitos/autorizações por edição e classificar PT-PT face a outras variedades. |
| CO-044 | Biblioteca Digital da DGE | em análise | Inventariar colecções e formatos; obter autorização escrita da DGE/Ministério para recolha e treino; validar PT-PT, estrutura documental e sobreposição com repositórios educativos. |
| CO-045 | Biblioteca Digital da FLUP | em análise | Inventariar publicações e licenças por item; esclarecer implicações da CC BY-ND 4.0 para pré-treino e derivados; validar idiomas, formatos e sobreposição académica. |
| CO-046 | Casa Comum — Fundação Mário Soares e Maria Barroso | em análise | Seleccionar fundos/séries; obter metadados e amostras; confirmar autorizações de titulares/Fundação, acesso a texto/OCR e condições de recolha; preservar contexto arquivístico. |
| CO-047 | RNOD — Registo Nacional de Objectos Digitais | em análise | Fixar snapshot e esquema de metadados; identificar fornecedores e objectos textuais; usar como índice, não como corpus independente; resolver duplicação e direitos na fonte depositária. |
| CO-048 | BibRia — Biblioteca Digital dos Municípios da Ria de Aveiro | em análise | Confirmar se o catálogo e endpoint BibRia permanecem activos; distinguir metas de digitalização de volume disponível; inventariar fundos, direitos por item e sobreposição regional. |
| CO-049 | AquaLibri — Biblioteca Digital do Cávado | em análise | Fixar snapshot DSpace e comunidades/colecções; testar OAI-PMH/API; preservar Dublin Core; auditar direitos por item, OCR, PT-PT e duplicação com bibliotecas regionais. |
| CO-050 | Biblioteca de Arte — Fundação Calouste Gulbenkian | em análise | Separar publicações de imagens/arquivos; obter autorização escrita para reprodução e treino quando aplicável; confirmar direitos de terceiros, formatos textuais e dimensão. |
| CO-051 | Biblioteca Digital Memórias de África e do Oriente | em análise | Verificar operação e manutenção actual do portal; separar catálogo de objectos digitais; auditar variante linguística, contexto histórico-colonial e direitos por obra/fundo. |

## Prioridades e dependências

1. Continuar a identificar e registar fontes candidatas, sem iniciar processamento em massa.
2. Para o EuroWeb-2512, confirmar os termos de utilização e a licença aplicável às fontes subjacentes; inspeccionar a configuração `pt`, os cinco níveis de qualidade e o esquema real dos Parquet.
3. Para o GigaVerbo-v2, fixar a revisão do Hub, analisar as licenças de cada fonte original e caracterizar a variante linguística; avaliar também sobreposição com outras fontes do projecto.
4. Para CulturaX, confirmar os termos de acesso e licenças herdadas de mC4/OSCAR; medir a variante portuguesa e a sobreposição com outras fontes.
5. Para CrawlPT, confirmar os termos de cada corpus componente e separar explicitamente o material brasileiro de qualquer potencial material europeu.
6. Para HPLT 2.0 cleaned, considerar que a versão 2.0 foi substituída por HPLT 3.0; justificar a escolha da v2, fixar revisão e confirmar os números do subconjunto `por_Latn` nos ficheiros originais.
7. Para HPLT 3.0, usar os mapas e o manifesto oficiais para validar shards, bins WDS, estatísticas e checksums de `por_Latn`; avaliar a vantagem face à v2 antes de considerar ambas para processamento.
8. Para FineWeb-2, confirmar a revisão exacta dos Parquet, distinguir os dados filtrados dos sufixados `_removed`, manter o split `test` isolado e auditar a relação entre o número de clusters MinHash e a política de amostragem pretendida.
9. Para FineWiki, fixar a revisão e os ficheiros da Wikipedia portuguesa; verificar a representação de tabelas, fórmulas, código, infoboxes e referências, bem como a distribuição de variantes. Deduplicar contra outras fontes com conteúdo da Wikipedia.
10. Para FinePDFs, verificar a qualidade da extracção de PDFs, OCR, ordem de leitura, tabelas/fórmulas e idioma por página; manter `test` isolado e analisar a adequação do material documental/educativo ao objectivo de pré-treino.
11. Para Arquivo.pt, seleccionar colecções/crawls concretos; obter e inventariar CDXJ antes da recolha WARC; respeitar limites das APIs e avaliar o pipeline `arquivo-pt` existente.
12. Para Internet Archive/Wayback, delimitar o âmbito por domínios, períodos e colecções; testar CDX com amostras e confirmar condições de acesso aos WARC antes de qualquer recolha em massa; distinguir o arquivo Web Wayback do catálogo geral de livros/media do archive.org e medir sobreposição com Arquivo.pt, Common Crawl e fontes já inventariadas.
13. Para Common Crawl, fixar crawls concretos e a revisão dos índices; usar primeiro o URL Index/estatísticas oficiais para delimitar a amostra portuguesa, sem descarregar arquivos integrais por pressuposto. Comparar URL, digest, timestamp e conteúdo com CO-001–CO-011; verificar direitos dos sítios de origem e requisitos de privacidade.
14. Para CorEGe-PT, fixar a revisão do dataset e o esquema efectivo do Parquet; auditar os direitos dos documentos individualmente e a compatibilidade da licença CC BY-NC-SA 4.0 com o uso pretendido; validar a classificação PT-PT e inspeccionar amostras de Markdown extraído por Docling, incluindo artefactos, segmentos em inglês e documentos com problemas de extracção.
15. Para CETEMPúblico, distinguir a versão 1.7 disponibilizada para download da versão 2.0 usada no AC/DC; obter confirmação escrita dos titulares sobre treino de modelos, redistribuição de derivados e eventual utilização comercial. Preservar extractos, identificadores, secções, semestres, títulos/autores e anotações; auditar duplicados e sobreposição com CHAVE e outros corpora jornalísticos.
16. Para o Repositório Aberto da UAb, inventariar comunidades/colecções e testar interfaces DSpace/OAI-PMH; recolher metadados antes dos ficheiros; filtrar acesso e licença por item, sem presumir licença global; avaliar PT-PT, extracção de PDFs e sobreposição com CorEGe-PT e outras fontes académicas.
17. Para ParlamentoPT, fixar a revisão HF e obter contagens/esquema exactos; confirmar se a política de dados abertos da AR cobre todos os documentos distribuídos; auditar OCR, datas, géneros documentais e PT-PT; medir duplicação com os restantes corpora parlamentares e derivados de Albertina.
18. Para ParlaMint-PT, fixar release v5.0 e preservar a distribuição anotada TEI, os checksums e a licença CC BY 4.0; confirmar estatísticas específicas PT e esquema; auditar enunciados, oradores, metadados, comentários extralinguísticos e anotação automática; medir sobreposição com CO-016 e outros corpora parlamentares.
19. Para PTPARL-D, confirmar acesso e termos personalizados do depósito ACNCA; verificar a correspondência entre o depósito de 2025 e a versão descrita no artigo; obter inventário, esquema e checksums; auditar OCR e atribuição de oradores e medir sobreposição com CO-016, CO-017, PTPARL e POPaD.
20. Para o Diário da República, delimitar séries, períodos e tipos de acto; confirmar condições técnicas e jurídicas de acesso automatizado/bulk; testar ELI, HTML/PDF, estrutura dos actos, OCR, dados pessoais e sobreposição com corpora parlamentares/crawls.
21. Auditar idioma, variante PT-PT/PT-BR, conteúdo, duplicados e sobreposição entre fontes antes de aprovar qualquer fonte para processamento.
22. Para Europarl, fixar distribuições e revisões, resolver a discrepância de contagens e a licença, validar alinhamento EN–PT, PT-PT e proveniência antes de qualquer aquisição.
23. Para EUR-Lex, delimitar colecções e estados jurídicos; testar Cellar/Data Dump e Formex; auditar direitos por tipo documental, estrutura, variante PT-PT e sobreposição com DRE.
24. Para DGT-TM, fixar releases/volumes 2024–2025; validar TMX e estatísticas PT, distinguir TUs de pares/documentos, auditar alinhamento manual/automático e sobreposição com EUR-Lex e JRC-Acquis.
25. Para DGSI/IGFEJ, delimitar as bases e tribunais; confirmar acesso bulk e reutilização com o IGFEJ; auditar selecção, pseudonimização, metadados, ECLI e duplicação com CSM/TC/DRE.
26. Para a BND, inventariar colecções e PURLs; testar METS, direitos por obra, acesso a imagens/texto e OCR; confirmar bulk e medir sobreposição com outras bibliotecas digitais e corpora.
27. Para PleIAs Portuguese-PD, fixar a revisão e os checksums dos sete Parquet; inspeccionar o esquema físico de todos os shards e resolver a incompatibilidade reportada pelo viewer; classificar idioma e variante distinguindo PT-PT histórico, PT-PT contemporâneo e PT-BR; auditar OCR, proveniência e direitos por obra/edição; medir sobreposição com BND, Wayback, Arquivo.pt e Common Crawl.

## Convenções

Estados permitidos: `por analisar`, `em análise`, `aprovado para processamento`, `em processamento`, `processado`, `rejeitado`, `suspenso`.

Nenhuma fonte fica aprovada para processamento apenas por ter uma classificação de qualidade publicada pelo fornecedor. A variante PT-PT tem de ser validada independentemente e os direitos de utilização têm de ser verificados para a versão concreta e respectivas fontes subjacentes.
