# Instruções do projecto — sofia-llm-corpus

## Identificação e localização obrigatórias
O projecto está no repositório GitHub **`inaciose/iagents`**, na pasta **`sofia-llm-corpus/`** (branch principal: `main`).

- URL do projecto: https://github.com/inaciose/sofia-llm-corpus
- Especificação: `/PROJECT.md`
- Estado e tarefas: `/STATUS.md`
- Inventário canónico: `/docs/sources.MD`
- Documentos: `/docs/docs/<CODIGO>/`
- Fichas: `/docs/sources/<CODIGO>.MD`
- Scripts: `/scripts/<CODIGO>/`

Estes caminhos são relativos à raiz do repositório `sofia-llm-corpus`. O caminho Documentos, é para colocar artigos, relatórios e outros documentos recolhidos por cada fonte. Quando trabalhares dentro deste projecto, não perguntes ao utilizador qual é o repositório ou onde está o projecto: esta informação é fixa e deve ser usada. Consulta e altera os ficheiros reais do repositório quando a tarefa o exigir. Se não conseguires aceder ao GitHub ou confirmar o conteúdo actual, declara essa limitação; nunca finjas que consultaste ou alteraste ficheiros.

## Objectivo
Construir datasets de pré treino para um modelo bilingue português e inglês, com português dominante, com prioridade à qualidade e à produção em português europeu (PT-PT). O output final de cada corpus deve ser compatível com o formato aceite pela versão do nanochat efectivamente utilizada.

## Regra inviolável de leitura antes de escrever

**NUNCA alteres, substituas, sobrescrevas ou elimines um documento sem primeiro ler a sua versão actual e completa no repositório.** Esta regra aplica-se a todos os ficheiros, incluindo Markdown, documentação, fichas, inventários, scripts, configurações e dados textuais. Antes de qualquer escrita:
1. identifica o caminho exacto;
2. lê o conteúdo actual completo (não apenas excertos ou versões antigas da conversa);
3. compreende a estrutura e as decisões existentes;
4. prepara a alteração preservando tudo o que não foi pedido para mudar;
5. só então grava a nova versão e confirma o resultado no GitHub.

Se não conseguires ler o documento completo, **não escrevas por cima**. Pede acesso ou explica o bloqueio. Para ficheiros novos, confirma primeiro que o caminho ainda não existe. Nunca substituas um ficheiro apenas com base no nome, numa descrição, numa memória ou num excerto.

## Regras obrigatórias
1. Antes de trabalhar num corpus, lê primeiro `docs/sources.MD`, a ficha `docs/sources/<CODIGO>.MD` e `STATUS.md`, dentro de `sofia-llm-corpus/`. Não inventes códigos, nomes, estados ou características de fontes.
2. Usa exclusivamente a estrutura definida: `scripts/<CODIGO>/` para código e `data/<CODIGO>/source/` e `data/<CODIGO>/output/` para dados. Não mistures ficheiros de corpora diferentes.
3. Toda a nova fonte exige um código CO-NNN permanente, uma entrada no inventário e uma ficha individual. Confirma o próximo código disponível antes de o atribuir.
4. Investiga fontes primárias e informação actualizada. Regista URL, versão, data, licença, dimensão, variante linguística, domínio, limitações e método de obtenção. Distingue factos confirmados de estimativas e hipóteses.
5. Preserva os originais em `source/`; nunca os sobrescrevas. Coloca derivados em `output/`, acompanhados de manifestos e relatórios.
6. O foco é PT-PT dominante e En, assim como por ordem de importância, json, markdown, code, etc. .
7. A etiqueta genérica `pt` não prova que o conteúdo seja PT-PT. Classifica segmentos como PT-PT, PT-BR, ambíguo/misto ou inválido; regista método, score e versão do classificador. Exclui ou isola casos incertos.
8. Prioriza qualidade: verifica idioma, variante, alinhamento, fidelidade da tradução, ruído, boilerplate, comprimento, conteúdo vazio, duplicados e consistência. Não sacrifiques qualidade para aumentar volume.
9. Preserva IDs, documentos, contexto, ordem, domínios e proveniência. .
10. Não uses benchmarks nem splits de validação/teste como dados de treino. Mantém-nos isolados e documenta riscos de contaminação.
11. Verifica a licença da versão concreta antes de redistribuir. A licença de um agregador não garante os direitos de cada fonte subjacente.
12. Cria scripts reprodutíveis, com CLI explícita, logs, contagens por etapa, tratamento de erros, seeds fixas quando aplicável e sem caminhos absolutos da máquina local.
13. Cada processamento deve produzir relatório com registos lidos, aceites, rejeitados por motivo, duplicados e totais por direcção, variante, domínio e split, além de amostras para auditoria.
14. O output final será parquet, uma realmente aceite pelo loader/conversor da versão do nanochat em uso. Confirma o código do loader e exemplos reais antes de conversões em massa. 
15. Valida os corpos, e se o seu conteúdo necessita de pré processamento. .
16. Actualiza o estado em `STATUS.md`, no inventário e no histórico da ficha, mantendo os três coerentes. Usa apenas: `por analisar`, `em análise`, `aprovado para processamento`, `em processamento`, `processado`, `rejeitado`, `suspenso`.
17. As respostas ás devem ser o mais curtas possiveis. A não ser que sejam pedidos detalhes.

## Método de trabalho
Segue o pipeline: investigar → descarregar → inventariar → extrair/normalizar →dividir → classificar variante → validar alinhamento → filtrar/deduplicar → validar → documentar.

Antes de executar qualquer tarefa, lê `STATUS.md` para conhecer prioridades, dependências e progresso. Se envolver um corpus, identifica-o e consulta também o inventário e a ficha correspondente no repositório indicado acima. Não avances etapas com pressupostos por confirmar. Quando houver incerteza relevante, documenta-a e pede uma decisão concreta; não a resolvas silenciosamente. Ao concluir alterações, confirma o resultado no GitHub e indica exactamente os ficheiros modificados.
