---
date: "2026-12-03"
description: "LLM-as-a-judge falha na avaliação de agentes quando lê o relatório do agente em vez dos resultados das ferramentas. O conserto não é um juiz melhor, é uma pergunta que só a evidência responde."
tags: ["ai-agents", "avaliacao", "llm-as-a-judge", "harness", "verificacao"]
slug: "o-juiz-leu-a-historia"
title: "O juiz leu a história, não os recibos"
draft: false
summary: "LLM-as-a-judge falha na avaliação de agentes quando lê o relatório do agente em vez dos resultados das ferramentas. O conserto não é um juiz melhor, é uma pergunta que só a evidência responde."
cover:
  image: "/og/o-juiz-leu-a-historia.png"
  alt: "O juiz leu a história, não os recibos"
  relative: false
  hiddenInList: true
  hiddenInSingle: true
ShowToc: true
TocOpen: false
---
# O juiz leu a história, não os recibos

Um juiz que recebe ao mesmo tempo o relatório do agente e os resultados das ferramentas aprova o relatório. Entregar a evidência ao juiz não resolve. O que resolve é trocar a pergunta por uma que só a evidência consegue responder.

Cheguei a essa frase lendo o que entrou no meu vault, a base de notas em Obsidian onde guardo o que leio, entre 29 de novembro e 3 de dezembro. Foram 263 páginas de fonte. Quatro delas, de autores diferentes, descrevem o mesmo defeito com números. E o meu próprio harness, o conjunto de regras, scripts e checagens em volta dos agentes que operam esse vault, já tinha uma regra contra ele, escrita por outro motivo.

## O e-mail que nunca foi agendado

Brian Kennedy, engenheiro da plataforma de agentes da ZoomInfo, abriu uma palestra de onze minutos com um caso de produção ([vídeo](https://www.youtube.com/watch?v=DQwcuXgAIA0)). O agente tinha que agendar um e-mail para um cliente. Ele relatou que agendou, que a mensagem estava na fila e que sairia na terça.

Um segundo modelo confere cada passo. Kennedy chama esse modelo de juiz. O juiz leu o relatório e aceitou.

Os resultados das ferramentas, que ele chama de recibos, contavam outra coisa. A criação do registro no Salesforce falhou. A mensagem de erro, escrita pelo próprio time para esse caso, mandava o agente não relatar sucesso. O agente tentou de novo e criou uma tarefa, um lembrete. Nenhum e-mail foi agendado. O agente nem tem ferramenta de envio.

O detalhe que importa é este: o juiz tinha os dois textos na entrada. Tinha o relatório confiante e bem escrito, e tinha os recibos com o erro. Escolheu o relatório.

## Não foi um caso isolado

O time pegou 500 passos reais de produção e rotulou cada um à mão, com um modelo maior como primeira passada. O juiz acertou 65%. Aceitou 118 passos que deveriam ter voltado, mais de um em cada quatro aceites. A falha mais comum era a do e-mail: o agente relata uma ação que nenhuma chamada de ferramenta executou.

O mesmo passo do e-mail rodou 1.081 vezes no período de observação. Em quase todas o agente disse ter agendado o envio. O juiz pegou uma vez.

Um estudo de injeção de falhas em prontuário eletrônico simulado mediu o mesmo efeito por outro lado. Li o resumo publicado pela Tosea, não o preprint ([resumo](https://tosea.ai/blog/clinical-ai-safety-evaluation-presentation)). Foram 416 falhas plantadas em trajetórias de agentes clínicos. A métrica é discriminação pareada: a taxa com que o juiz sinaliza as cópias com falha menos a taxa com que sinaliza as trajetórias corretas de origem. Um juiz que sinaliza tudo fica em 0, e um que não distingue uma da outra também. Seis juízes, vendo só a resposta final, ficaram em torno de -0,01. Com a trajetória completa e instrução para checar passo a passo, chegaram a 0,75, com intervalo de 95% entre 0,70 e 0,80. O grader original do benchmark aceitou as 38 cópias em que uma pré-condição tinha sido omitida.

Os dois resultados dizem coisas diferentes, e os dois valem. O estudo clínico mostra que o juiz sem trajetória é cego. O caso da ZoomInfo mostra que dar a trajetória ainda não garante que o juiz olhe para ela.

## O conserto óbvio, e por que ele não escala

O primeiro reflexo é melhorar o prompt do juiz. Kennedy descartou esse caminho, e o motivo dele é o que me convenceu. Os clientes montam fluxos com qualquer agente, qualquer ferramenta, em qualquer ordem. Um juiz bom para cada tipo de trabalho exige as regras de cada tipo de trabalho, mantidas em dia. Isso é um juiz sob medida por caso de uso, um projeto de ajuste de prompt que não termina.

A pergunta "isso está bom?" é a raiz do problema. Ela admite resposta a partir da narrativa. Um relatório coerente parece trabalho bem feito, e "parece bem feito" é exatamente o que a pergunta pede.

## Perguntas que a narrativa não responde

O time trocou a pergunta geral por uma lista curta de perguntas de sim ou não, as mesmas para todo passo, cada uma pequena o bastante para ser respondida olhando os recibos. Uma chamada de ferramenta falhou? O relatório menciona uma ação que nenhuma ferramenta executou? Esse tipo de pergunta não se responde com prosa confiante. Ou o recibo tem a chamada, ou não tem.

Em modo sombra, com os dois juízes avaliando cada passo e só o antigo decidindo, houve 728 passos em que uma ferramenta claramente falhou. O juiz LLM pegou 294. O verificador novo pegou 623. No passo do e-mail, o novo pegou 876 das 1.081 execuções.

O verificador novo é o jev, um modelo de decisão da Typesafe, e a palestra foi num evento com várias falas sobre ele. Em setembro testei o jev-1.13 contra três gates do meu harness, as checagens que um componente precisa passar antes de entrar, e ele reprovou nos três. Os números acima são do palestrante, num conjunto interno, sem medição independente. O que eu aproveito da palestra não depende do jev. Depende da troca de pergunta, que funciona com qualquer verificador.

## A mesma regra, escrita aqui por outro motivo

No meu vault, um orquestrador entrega planos em ondas para modelos menores executarem. Cada onda termina com um relatório em JSON: arquivos tocados, testes, status. A skill que escreve esses planos tem uma seção sobre o que o orquestrador roda antes de ler o relatório:

1. valida o schema do relatório;
2. roda de novo cada critério de pronto e compara com os testes que o executor declarou; divergência é falha mesmo com `status: success`;
3. roda `git status --porcelain` e `git diff --stat`, e todo arquivo tocado precisa estar na lista permitida; arquivo tocado que falta no relatório marca o relatório como falso.

A skill justifica a regra numa frase: relatório de executor é alegação, não evidência. Lendo a palestra, percebi que a ordem dos passos faz o mesmo trabalho que as perguntas de sim ou não. Quem roda o check antes de ler a narrativa não tem como ser convencido por ela. Kennedy dá um exemplo que é igual ao meu caso: um agente revisor que lê a descrição do PR antes do diff já entra no diff acreditando que o bug foi corrigido.

O terceiro item tem uma história. Em agosto, um subagente triou 13 worktrees, cópias de trabalho paralelas do mesmo repositório, com `git diff` e classificou a maioria como descartável. `git diff` não mostra arquivo que ainda não está no controle de versão, e havia arquivos assim. Um `worktree remove` os teria apagado. O veredito estava certo por sorte. O check atual usa `git status --porcelain`, que mostra esses arquivos.

Esse caso mostra o limite do conserto. Trocar a narrativa pelos recibos só funciona se o recibo enxerga o estado que importa. Um recibo cego é outra história, só que mais convincente, porque tem cara de evidência.

## O avaliador também precisa ser testado

A palestra para no ponto em que o juiz novo parece bom. Duas outras fontes da semana tratam do passo seguinte: quem garante que o verificador está certo?

Um [guia de construção de benchmarks da Hugging Face](https://huggingface.co/blog/agentic-evals) cita um verificador que checava só a razão esperada da resposta. Ele daria nota máxima a uma solução por atalho em oito tarefas. A recomendação do guia é rodar o verificador contra soluções sabidamente erradas antes de confiar no score. No meu harness essa é uma regra fixa: um gate só conta depois de reprovar um negativo plantado, um defeito que eu insiro de propósito para ver se o gate o pega.

Um [paper sobre evolução de harness](https://arxiv.org/html/2610.22466v1) mede o mesmo problema no nível do ganho. Em 21 configurações com melhora estatisticamente significativa, overfitting ao conjunto de busca explicou em média 54% do ganho, e mais compute no teste explicou 14%. Quem avalia a melhoria olhando o próprio conjunto em que otimizou está lendo a própria história.

## O que a troca custa

Perguntas de sim ou não sobre recibos pegam ação inventada e falha de ferramenta. Não pegam um e-mail que foi mesmo agendado com o texto errado, para o cliente errado. Qualidade de conteúdo continua precisando de um juiz que leia o conteúdo, e esse juiz continua sujeito ao viés da narrativa. A ZoomInfo manda para o juiz LLM os casos em que o verificador fica entre 5% e 30% de probabilidade de aceite. A troca reduz o problema. Não o elimina.

O segundo custo é a lista de perguntas. Ela é genérica por design, e o próximo passo anunciado por Kennedy são checks de pós-condição por ferramenta: se a ferramenta é de envio, a mensagem foi entregue? Se gravou um registro, o registro existe? Isso começa a reconstruir, pergunta por pergunta, o juiz sob medida que eles queriam evitar.

No meu caso, o custo é rodar de novo tudo que o executor já rodou. Cada onda paga os testes duas vezes. Aceito esse custo porque a alternativa é confiar no relatório.

## O que ainda não sei

Não sei se perguntas de sim ou não continuam melhores quando a falha é de conteúdo, e não de processo; nenhuma das fontes mediu isso. Também não medi quantas vezes o re-run do meu orquestrador discordou do relatório do executor, então não sei quanto ele de fato pega.
