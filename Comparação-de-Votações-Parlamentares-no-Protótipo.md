## Objetivo

O protótipo de Iris compara as escolhas de usuários com os votos de 10 deputados federais selecionados.

Os deputados foram selecionados por quantidade de votos nas eleições de 2022, excluídos os que não tem pleno exercício de suas funções durante o mandato por motivos de cassação e quaisquer indisponibilidades.

O sistema identifica afinidades políticas através da análise de posicionamentos em questões-chave do cenário político brasileiro.

## Registro de Votos por Deputado

| Deputado | Votação 1 | Votação 2 | Votação 3 | Votação 4 | Votação 5 | Votação 6 |
|----------|-----------|-----------|-----------|-----------|-----------|-----------|
| Nikolas Ferreira | Ausente | Sim | Não | Não | Sim | Não |
| Guilherme Boulos | Não | Não | Sim | Não | Não | Sim |
| Ricardo Salles | Sim | Ausente | Não | Não | Ausente | Não |
| Tabata Amaral | Não | Não | Sim | Sim | Não | Sim |
| Celso Russomanno | Ausente | Sim | Sim | Sim | Sim | Sim |
| Kim Kataguiri | Sim | Sim | Sim | Não | Não | Não |
| Amom Mandel | Não | Não | Sim | Sim | Não | Sim |
| Erika Hilton | Não | Não | Sim | Não | Não | Sim |
| Delegado Palumbo | Sim | Sim | Não | Não | Não | Não |
| Hercílio Diniz | Sim | Não | Sim | Sim | Sim | Sim |

## Metodologia de Comparação

### Cálculo de Afinidade

Para calcular a afinidade entre usuário e deputado, utilizamos a **distância de Jaccard modificada**, que considera:

1. **Votos coincidentes**: Mesmo voto (Sim/Sim ou Não/Não) = +1 ponto
2. **Votos divergentes**: Votos opostos (Sim/Não ou Não/Sim) = -1 ponto  
3. **Ausências**: Não pontuam (nem positiva nem negativamente)
4. **Peso**: Cada votação tem peso igual (pode ser ajustado futuramente)

### Fórmula de Cálculo

```
Afinidade = (Votos Coincidentes - Votos Divergentes) / Total de Votações Comparáveis × 100

Onde:
- Total de Votações Comparáveis = 6 - (Ausências do Usuário + Ausências do Deputado)
- Resultado varia de -100% (oposição total) a +100% (afinidade total)
```

### Tratamento de Ausências

- **Ausência do usuário**: A votação não é considerada no cálculo
- **Ausência do deputado**: A votação não é considerada no cálculo  
- **Ambos ausentes**: Não afeta o cálculo (nem positiva nem negativamente)

## Votações Selecionadas

### Critérios de Seleção

1. **Valor ideológico**: Proposições que revelam posicionamentos claros em diferentes espectros políticos
2. **Votações em plenário**: Permitindo análise de ausências estratégicas
3. **Período relevante**: Votações entre 2023-2025 com todos os deputados em exercício
4. **Debate público**: Questões que geraram ampla discussão na sociedade

> Observe que o  documento usa as palavras "hoje" e "atualmente" para efeito de imersão no contexto que origina a proposição, é possível que essa contextualização não reflita o estado político e social atual.

## VOTAÇÃO 1: Demarcação de Terras Indígenas

**O que está sendo decidido:**
Um projeto que muda as regras para criar reservas indígenas no Brasil. A proposta diz que só podem virar terra indígena os locais onde havia índios morando no dia 5 de outubro de 1988 (quando a Constituição foi aprovada).

**Como funciona hoje:**
Atualmente, terras tradicionalmente ocupadas por povos indígenas podem ser demarcadas mesmo que tenham sido invadidas ou que os índios tenham sido expulsos antes de 1988.

**O que mudaria com o projeto:**
- Só poderiam virar reservas indígenas as terras onde havia índios morando em 5 de outubro de 1988
- Terras onde os índios foram expulsos antes dessa data não poderiam mais ser demarcadas
- Forças de segurança e obras poderiam entrar em terras indígenas sem consultar as comunidades
- Demarcações já feitas poderiam ser revistas

**Argumentos a favor:**
- Daria mais segurança para proprietários rurais sobre suas terras
- Permitiria usar essas áreas para agricultura e mineração
- Seguiria uma data fixa e clara (Constituição de 1988)

**Argumentos contra:**
- Prejudicaria povos que foram expulsos de suas terras por conflitos
- Violaria direitos históricos dos povos indígenas
- Contrariaria tratados internacionais que o Brasil assinou
- Colocaria em risco a cultura e sobrevivência indígena

## VOTAÇÃO 2: Licenciamento Ambiental

**O que está sendo decidido:**
Um projeto que muda as regras para conseguir autorização para obras e atividades que podem afetar o meio ambiente (licenciamento ambiental).

**Como funciona hoje:**
Para fazer obras que podem impactar a natureza, é preciso pedir autorização aos órgãos ambientais, que avaliam os riscos e podem aprovar, negar ou pedir mudanças no projeto.

**O que mudaria com o projeto:**
- Processos mais rápidos com prazos menores para análise
- Algumas atividades ficariam dispensadas de licenciamento (como ampliação de estradas, pequenas fazendas, tratamento de água)
- Criação da "Licença Especial" para obras consideradas estratégicas, mesmo com alto impacto ambiental
- Menos exigências e fiscalização para vários tipos de empreendimentos

**Argumentos a favor:**
- Reduziria burocracia e custos para empresas
- Agilizaria obras importantes para o desenvolvimento
- Atrairia mais investimentos para o país
- Simplificaria regras confusas e contraditórias

**Argumentos contra:**
- Enfraqueceria a proteção ao meio ambiente
- Aumentaria o risco de poluição e desmatamento
- Reduziria controle sobre atividades perigosas
- Prejudicaria comunidades que vivem próximas a grandes obras

## VOTAÇÃO 3: Reforma Tributária

**O que está sendo decidido:**
Uma mudança grande no sistema de impostos brasileiro, substituindo cinco impostos diferentes por dois impostos únicos sobre consumo.

**Como funciona hoje:**
Existem vários impostos sobre produtos e serviços (IPI, PIS, Cofins, ICMS, ISS) com regras diferentes em cada estado e município, tornando o sistema complexo.

**O que mudaria com o projeto:**
- Os cinco impostos atuais virariam apenas dois: um federal e outro estadual/municipal
- Regras iguais para todo o Brasil
- Produtos da cesta básica ficariam sem imposto
- Cigarros, bebidas e outros produtos prejudiciais à saúde teriam imposto extra
- Mudança gradual ao longo dos anos

**Argumentos a favor:**
- Simplificaria muito o sistema de impostos
- Acabaria com a "guerra fiscal" entre estados
- Tornaria os preços mais transparentes para o consumidor
- Facilitaria a vida das empresas e do comércio

**Argumentos contra:**
- Poderia aumentar impostos em alguns setores
- Estados e municípios perderiam autonomia para definir impostos
- Pequenas empresas poderiam ser prejudicadas
- Mudança muito grande pode gerar problemas na transição

## VOTAÇÃO 4: Controle de Gastos Públicos (Arcabouço Fiscal)

**O que está sendo decidido:**
Novas regras para controlar quanto o governo pode gastar e se endividar, substituindo o "teto de gastos" anterior.

**Como funciona hoje:**
O governo federal precisa seguir regras para não gastar mais do que arrecada e não se endividar demais, mas as regras atuais estão sendo questionadas.

**O que mudaria com o projeto:**
- Criaria novos limites e controles para os gastos do governo
- Estabeleceria "gatilhos" que cortariam gastos automaticamente se necessário
- Permitiria alguns aumentos de gastos em situações específicas
- Daria mais flexibilidade que as regras anteriores, mas com controles

**Argumentos a favor:**
- Garantiria responsabilidade com o dinheiro público
- Controlaria a inflação e estabilizaria a economia
- Daria confiança para investidores
- Evitaria crise fiscal no futuro

**Argumentos contra:**
- Limitaria investimentos em áreas importantes como saúde e educação
- Poderia dificultar respostas a crises econômicas
- Restringiria programas sociais
- Priorizaria interesses financeiros sobre necessidades da população

## VOTAÇÃO 5: Proteção de Deputados e Senadores

**O que está sendo decidido:**
Mudanças nas regras para prender deputados e senadores ou abrir processos criminais contra eles.

**Como funciona hoje:**
Deputados e senadores têm algumas proteções especiais (imunidades), mas podem ser presos e processados em certas situações, especialmente por crimes graves.

**O que mudaria com o projeto:**
- Seria mais difícil prender deputados e senadores
- O Congresso teria mais poder para autorizar ou não investigações
- Aumentaria as proteções contra processos judiciais
- Limitaria a ação de juízes e procuradores sobre parlamentares

**Argumentos a favor:**
- Protegeria parlamentares de perseguições políticas
- Garantiria independência do Congresso
- Evitaria uso político da Justiça contra opositores
- Preservaria a separação entre os poderes

**Argumentos contra:**
- Dificultaria combate à corrupção
- Criaria privilégios excessivos para políticos
- Enfraqueceria a Justiça e investigações
- Geraria impunidade para crimes graves

## VOTAÇÃO 6: Cotas Raciais em Concursos Públicos

**O que está sendo decidido:**
Ampliação das cotas raciais para concursos públicos federais, aumentando a porcentagem de vagas reservadas.

**Como funciona hoje:**
Desde 2014, 20% das vagas em concursos federais são reservadas para pessoas negras (pretas e pardas).

**O que mudaria com o projeto:**
- Aumentaria de 20% para 30% as vagas reservadas
- Incluiria também indígenas e quilombolas nas cotas
- Valeria para qualquer concurso com 2 ou mais vagas
- Sistema de autodeclaração racial
- Lei valeria por 10 anos

**Argumentos a favor:**
- Corrigiria desigualdades históricas no serviço público
- Aumentaria representatividade de grupos marginalizados
- Democratizaria acesso a cargos públicos
- Promoveria justiça social e reparação histórica

**Argumentos contra:**
- Poderia prejudicar candidatos por critérios raciais
- Questionamentos sobre autodeclaração e fraudes
- Mérito individual deveria ser o único critério
- Geraria divisões e conflitos raciais

## Fontes Consultadas

- [Congresso em Foco - Cotas raciais](https://www.congressoemfoco.com.br/noticia/5722/cotas-para-negros-em-concursos-publicos-veja-como-cada-deputado-votou)
- [CNN Brasil - Licenciamento ambiental](https://www.cnnbrasil.com.br/politica/veja-como-votaram-os-deputados-no-projeto-de-lei-do-licenciamento-ambiental/)
- [Jota - Reforma tributária](https://www.jota.info/tributos/reforma-tributaria-especialistas-divergem-sobre-a-proposta-e-temem-judicializacao)
- [CNN Brasil - PEC da Blindagem](https://www.cnnbrasil.com.br/politica/pec-da-blindagem-saiba-como-votou-cada-deputado/)
- [G1 - Arcabouço fiscal](https://g1.globo.com/politica/noticia/2023/05/23/novo-arcabouco-veja-como-votou-cada-deputado.ghtml)
- [G1 - Marco temporal](https://g1.globo.com/politica/noticia/2023/05/30/marco-temporal-veja-como-votou-cada-deputado.ghtml)
- [Câmara dos Deputados - Documentos oficiais](https://www.camara.leg.br)