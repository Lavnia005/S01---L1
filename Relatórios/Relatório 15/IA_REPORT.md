# Relatório de Uso de Inteligência Artificial (IA_REPORT.md)

- **Identificação:** Lavínia Silva Andrade
- **Matrícula / Inatel:** 788
- **Modelo Utilizado:** ChatGPT (OpenAI)

## 1. Histórico de Prompts e Respostas Obtidas

### Prompt 1 — Exercício 1: Mercador Apto

**Prompt enviado:**

> na regra de mercador apto, fiquei com dúvida sobre como verificar se a cidade base pertence ao mesmo reino ou a um reino aliado, como utilizar o operador ou nessa condição?

**Resposta obtida:**

Foi explicado que o ponto e vírgula (`;`) representa o operador lógico OU em Prolog. Assim, é possível verificar se o reino da cidade-base é igual ao reino informado ou se existe uma aliança entre eles, utilizando o predicado `aliado/2`.

Também foi esclarecido que o operador `\+` permite verificar a ausência de um fato, sendo utilizado para garantir que o mercador não esteja banido.

### Prompt 2 — Exercício 2: Troca entre Vizinhos

**Prompt enviado:**

> na regra de troca, como faço para verificar se existe uma rota entre duas cidades independentemente do sentido? e como verifico se uma delas produz algo que a outra não produz?

**Resposta obtida:**

Foi explicado que o operador OU (`;`) pode ser utilizado para verificar a existência de uma rota nos dois sentidos, consultando `rota(C1, C2, _)` ou `rota(C2, C1, _)`.

Também foi esclarecido que o predicado `produz/2`, combinado com o operador `\+`, permite verificar se um produto de uma cidade não é produzido pela outra.

### Prompt 3 — Exercício 3: Viagem por um Só Meio

**Prompt enviado:**

> na parte recursiva de por meio, por que preciso chamar a própria regra novamente? como faço para garantir que todas as rotas utilizem o mesmo meio de transporte?

**Resposta obtida:**

Foi explicado que a recursividade permite continuar verificando as rotas a partir de uma cidade intermediária até encontrar o destino.

Para garantir que o percurso utilize apenas um meio de transporte, a variável `Meio` deve ser mantida nas chamadas da regra, tanto no predicado `rota/3` quanto na chamada recursiva de `por_meio/3`.

### Prompt 4 — Exercício 4: Rota Segura

**Prompt enviado:**

> em rota segura, fiquei com dúvida sobre onde colocar a verificação de cidade sitiada na parte recursiva, por que preciso verificar tanto o intermediário quanto o destino?

**Resposta obtida:**

Foi explicado que, no caso base, é necessário verificar se o destino não está sitiado.

No passo recursivo, é necessário verificar se a cidade intermediária também não está sitiada antes de continuar o percurso. Dessa forma, a regra impede que o caminho passe por cidades que estejam nessa condição.

## 2. Relatório de Aprendizado

- **Como a resposta ajudou na solução dos problemas:** A inteligência artificial auxiliou no esclarecimento de algumas dúvidas específicas que surgiram durante a implementação dos exercícios, principalmente em relação aos operadores lógicos, à comparação de informações e à construção das regras recursivas.
- **De que forma ela solucionou as minhas dúvidas:** As explicações ajudaram a compreender melhor como combinar condições utilizando os operadores E e OU, verificar a ausência de determinados fatos e organizar as chamadas recursivas. Também contribuíram para entender como aplicar essas estruturas de acordo com as condições de cada exercício.

- **O que aprendi para aplicar em problemas futuros:** Aprendi a utilizar diferentes predicados para relacionar informações, combinar condições lógicas e desenvolver regras recursivas em Prolog. Também compreendi melhor como percorrer relações entre elementos e como utilizar consultas para verificar os resultados obtidos.

- **Como utilizei a inteligência artificial:** O ChatGPT foi utilizado como ferramenta complementar para esclarecer dúvidas pontuais durante a realização da atividade.
