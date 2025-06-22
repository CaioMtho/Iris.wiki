Íris utiliza de métricas desenvolvidas para tornar a fiscalização quantificável a partir da observação e interpretação dos dados, acreditamos que estes métodos são os mais eficientes e justos. Para fins de transparência e registro, estão descritos aqui cada um desses métodos, atualizado de forma a refletir o estado atual do seu funcionamento.

## Classificação Ideológica

A lógica de classificação ideológica usada por Íris é baseada em eixos representativos relevantes, possibilitando abranger diferentes aspectos dos valores políticos dos envolvidos e consequentemente estar mais alinhado ao que estes de fato pensam, sem recorrer a soluções simplistas como “direita” e “esquerda”.

Cada eixo recebe uma pontuação de 0 a 10 em números reais, a pontuação determina o rótulo naquele eixo, uma pontuação de 3,5 a 6,5 confere o rótulo “moderado”, as demais variam de acordo. Observe que os rótulos são meramente usados para apresentar a informação, internamente, somente a pontuação é usada.

Todas as pontuações são então tratadas como vetores, podemos agrupar e comparar as posições ideológicas usando operações vetoriais.

### Eixo Econômico (Eco)

Intervencionista ←→ Liberal

Mede o grau de defesa da intervenção do Estado sobre a economia

### Eixo Sociocultural (Soc)

Progressista ←→ Conservador

Avalia as posições quanto a questões culturais e sociais, como a preservação de costumes.

### Eixo Autoritarismo (Aut)

Democrático ←→ Autoritário

Mede o comprometimento com valores democráticos e instituições.

### Eixo Ambiental (Amb)

Ecocêntrico ←→ Desenvolvimentista

Avalia a relação entre protecionismo ambiental e desenvolvimento econômico.

### Eixo Estatal-Comunitário (Est)

Centralista ←→ Comunitarista

Avalia a confiança na solução dos problemas pelo Estado em oposição a comunidades locais ou ONGs.

## Índice de Coerência Ideológica (ICI)

O índice de coerência ideológica é uma maneira de verificar o quão consistentes são as decisões e posicionamentos de uma pessoa ou candidato ao longo do tempo, considerando diferentes dimensões do pensamento político. A lógica começa com a definição de um perfil‑base, composto por uma matriz de pontuações numéricas para cada eixo ideológico relevante. A cada nova manifestação – uma votação, uma proposta ou uma declaração pública –, obtém‑se uma amostra com as mesmas dimensões do perfil‑base, mas não necessariamente todas elas preenchidas, pois algumas situações não têm relação com todos os eixos.

A coerência de cada amostra é calculada a partir da distância euclidiana entre os valores registrados naquela amostra e o perfil‑base. Essa distância representa o quão próximo ou distante uma decisão está do padrão estabelecido para aquele eixo ou conjunto de eixos. A distância máxima possível para cada amostra depende do número de eixos envolvidos e do intervalo de variação de cada eixo (de 0 a 10), de modo que o impacto de cada decisão passa a ser avaliado proporcionalmente ao que poderia variar.

A partir dessa distância, determina‑se a coerência para cada amostra, utilizando uma relação simples: quanto menor a distância entre amostra e perfil‑base, maior a coerência, e vice‑versa. Essa relação se expressa pela fórmula $c_i = 100 \times (1 - \frac{d_i}{d_\text{max}})$ , o que garante que todas as amostras possam ser convertidas para uma escala clara e intuitiva de 0 a 100, em que 100 representa uma aderência total ao perfil inicial e 0 representa uma distância máxima possível. Nos casos em que uma amostra não contém dados para todos os eixos, simplesmente não são considerados para o cálculo, preservando a consistência do método e evitando penalização indevida.

A coerência final do candidato ao longo do tempo é obtida pela média simples dos índices de todas as amostras válidas. Dessa maneira, o índice final reflete não uma avaliação qualitativa das suas escolhas, mas sim uma medida clara e técnica do quão previsível e alinhado tem sido seu posicionamento em relação à matriz definida para representar sua linha de pensamento inicial. Dessa forma, o índice de coerência ideológica torna possível comunicar ao público uma informação clara e direta, auxiliando tanto o entendimento das mudanças ou manutenção de uma linha de pensamento, como a análise crítica do quão firme e previsível um candidato tem sido ao longo do seu histórico.