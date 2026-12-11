# Métricas do estudo de caso da F5: medições e método

[English version](README.en.md)

Este repositório documenta de onde vêm os números do estudo de caso da F5 no meu portfólio:
<https://jonasaaugusto.github.io/casos/f5/>

O código é privado e pertence à F5. Aqui não há código, só os números, a data em que foram medidos e o método usado para chegar a cada um.

- **Valor no site (26/11/2026):** retrato dos números publicado no portfólio em 26/11/2026.
- **Medição 11/12/2026:** recontagem feita em 11/12/2026, sobre os repositórios privados, com os métodos descritos abaixo.

## Tabela de métricas

| Métrica | Método | Valor no site (26/11) | Medição 11/12 | Situação |
|---|---|---|---|---|
| Rotas da API de vendas | Rotas HTTP documentadas e numeradas na documentação da API | 93 | 108 | Confere; cresceu |
| Testes da API de vendas | Contagem estática de funções de teste (`def test_`) em arquivos de teste Python | 162 arquivos / ~2.239 testes | 195 arquivos / 2.671 testes | Confere; cresceu |
| Testes da automação de navegador (Selenium) | Contagem estática de funções de teste (`def test_`) em arquivos de teste Python | 136 arquivos / ~1.997 testes | 142 arquivos / 2.040 testes | Confere |
| Blocos do chatbot de vendas (Blip) | Contagem documentada de blocos, incluindo sub-blocos | 299 blocos em 8 grupos | 299 blocos em 8 grupos; o export do fluxo tem 203 chaves de topo | Métodos diferentes, ambos explicados abaixo |
| Validador do chatbot | Contagem de etiquetas de regra distintas e de checagens individuais no validador | "na ordem de 100 regras" | 130 etiquetas distintas / 286 checagens | Confere |
| Scripts de mudança idempotentes do chatbot | Contagem de scripts de mudança presentes no repositório | 162 | 87 | O 162 não se reproduz; o site foi corrigido para 87 |
| Painel de operação: tamanho | Linhas de código Python + JavaScript, sem testes e sem bibliotecas de terceiros | ~18 mil linhas | ~29.600 (13.349 Python + 16.230 JS) | Cresceu |
| Painel de operação: testes | Funções de teste do back-end (pytest) e chamadas `it()`/`test()` do front-end | ~318 back (22 arquivos) + 33 front | 487 back / 29 front | Cresceu |
| Agente de pós-venda: testes | Contagem estática de chamadas `it()`/`test()` (Jest/Vitest) | "6.000+ testes" | 4.732 chamadas em 337 arquivos (1.793 só no módulo do agente) | O 6.000+ não se reproduz e foi retirado do site |
| Bateria de avaliação do agente de pós-venda | Rodadas registradas da bateria adversarial (100 conversas, 10 juízes LLM por rodada) | Nota de 44 para 99 | 83 rodadas; últimas: r49 99 (2 críticas), r50 97 (2), r51 99 (3), r52 99 (1), r53 99 (2) | Portão de produção (0 críticas) ainda não cumprido; piloto com clientes reais desde 02/12/2026 |
| Correções catalogadas do agente | Contagem de entradas no catálogo de correções, por estado | 221 | 264 (215 aprovadas no reteste; 49 em outro estado) | Cresceu |
| Bot de desconto na conta de luz | Contagem estática de funções de teste (`def test_`) em base de código separada | - | 478 funções de teste em 36 arquivos | Medido em 11/12 |
| Servidor dos números (Redroid em Hetzner) | Medições manuais registradas em 25–26/11/2026 | Boot ~20 s e ~1,1 GB por celular; 2 celulares em 8 GB; 3º recusado; trava de 2 SMS por 24 h | Não re-medível por script | Documentado nas medições de 25–26/11 |

## Como as contagens foram feitas

- **Rotas HTTP da API de vendas (FastAPI):** contagem das rotas listadas e numeradas na documentação da própria API. Cada rota é um par método + caminho.
- **Testes em Python (pytest):** contagem estática, sem executar a suíte. Conta-se cada função cuja definição começa com `def test_` dentro dos arquivos de teste (arquivos cujo nome começa com `test_`). Testes parametrizados contam uma vez só, porque a contagem é feita no texto do código, e não em tempo de execução.
- **Testes em JavaScript/TypeScript (Jest/Vitest):** contagem estática das chamadas `it(` e `test(` nos arquivos de teste. Casos gerados em tempo de execução (por exemplo `it.each` com uma tabela de entradas) contam uma vez só.
- **Blocos do chatbot (Blip):** são dois números com métodos diferentes. O 299 vem da contagem documentada do fluxo, que inclui sub-blocos e os agrupa em 8 grupos. O 203 é o número de chaves no nível de topo do arquivo exportado do fluxo, que não separa os sub-blocos. Os dois são corretos para o que medem.
- **Validador do chatbot:** cada regra tem uma etiqueta. Contam-se as etiquetas distintas (130) e o total de pontos do código em que uma checagem é feita (286), já que uma mesma regra pode ser checada em mais de um lugar.
- **Scripts de mudança idempotentes:** contagem dos scripts de mudança do fluxo do chatbot presentes no repositório na data da medição.
- **Linhas do painel de operação:** linhas de código Python e JavaScript, excluindo arquivos de teste e bibliotecas de terceiros copiadas para o projeto.
- **Bateria de avaliação do agente:** cada rodada roda 100 conversas adversariais contra o agente, e cada conversa é julgada por 10 juízes LLM. A rodada recebe uma nota de 0 a 100 e uma contagem de falhas críticas. O portão para produção exige 0 críticas.
- **Correções catalogadas:** contagem das entradas do catálogo de correções do agente, separadas pelo estado registrado (aprovada no reteste ou outro estado).
- **Servidor dos números:** tempo de boot, memória por celular emulado (Redroid) e limite de celulares foram medidos manualmente no servidor em 25–26/11/2026 e registrados na época. Não há script que refaça essa medição.

## Limitações

- O código é privado e pertence à F5. Por isso os números vêm de contagens estáticas que eu mesmo rodei sobre os repositórios; não é possível reproduzi-las sem acesso ao código.
- Cada número tem data. Os do site são um retrato de 26/11/2026; a recontagem é de 11/12/2026. Os projetos continuam ativos, então os números mudam.
- Números que não se reproduziram na recontagem (os "6.000+ testes" do agente de pós-venda e os 162 scripts de mudança do chatbot) foram retirados ou corrigidos no portfólio.
- Contagens estáticas não dizem se os testes passam; dizem quantos testes existem no código.
