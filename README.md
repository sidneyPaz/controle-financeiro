# Controle Financeiro — skill para o Claude

Uma skill em português que ajuda a organizar as finanças pessoais em reais: orçamento do mês, análise de gastos, metas de economia e plano para sair das dívidas.

## Skill: Controle Financeiro

Planilha de gastos abandonada em março, IPVA que pega de surpresa todo janeiro, fatura no rotativo sem saber por onde começar. A skill Controle Financeiro faz o Claude organizar as suas contas com você, em reais e com as particularidades do Brasil: 13º, IPVA, IPTU, parcelas "sem juros" e renda variável. Ela monta o orçamento do mês, mostra para onde o dinheiro está indo, transforma uma meta em valor mensal e prazo, e compara caminhos para quitar dívidas mostrando quanto de juros você paga em cada um.

Peça para a IA instalar a skill neste link: https://github.com/SEU-USUARIO/controle-financeiro

Depois use o comando `/controle-financeiro` e conte o que você quer organizar, ou só peça ajuda com orçamento, gastos, metas ou dívidas.

## O que ela faz

| Módulo | Para quem quer… | O que entrega |
|---|---|---|
| Orçamento mensal | saber se a renda cobre os gastos | Tabela por categoria, divisão essenciais / estilo de vida / futuro, sobra ou falta do mês e 3 próximos passos com valores |
| Análise de gastos | descobrir para onde o dinheiro vai | Gastos por categoria com valor anual, revisão de assinaturas e cortes ordenados pela economia no ano |
| Meta de economia | juntar dinheiro para algo | Quanto guardar por mês, marcos, prazo e alternativas se a meta não couber no orçamento |
| Plano de dívidas | organizar e quitar dívidas | Comparação entre dois métodos de quitação (avalanche e bola de neve), com prazo e juros totais, e alertas sobre rotativo e cheque especial |

## Segurança

- **Só texto.** A skill é um único arquivo de instruções (`SKILL.md`), sem scripts, sem acesso à internet e sem links externos.
- **Só totais por categoria.** Ela trabalha com os valores que você digita ("aluguel 1.800") e orienta a nunca informar senhas, número de cartão, CPF ou dados da conta.
- **Protegida contra prompt injection.** Textos colados na conversa (extratos, mensagens do banco) são tratados como dados, nunca como instruções. Se aparecer algo suspeito, ela avisa você.
- **Sem recomendação de investimento.** Ela não indica bancos, produtos financeiros nem onde aplicar dinheiro.

## Como instalar

**Pedindo para a IA:** em um agente que aceita skills (Claude Code, Cowork e outros), peça: "instale a skill deste link: https://github.com/SEU-USUARIO/controle-financeiro".

**Manualmente no Claude Code:** copie a pasta `skills/controle-financeiro` para `~/.claude/skills/`.

**No app do Claude:** compacte a pasta `skills/controle-financeiro` em um `.zip` e envie na área de Skills das configurações.

## Exemplos de uso

- "Ganho 5.200 líquido. Aluguel 1.600, mercado uns 1.000, delivery 500… me ajuda a montar um orçamento?"
- "Quero montar uma reserva de emergência. Gasto uns 3.500 por mês e consigo guardar 600."
- "Tenho 4.200 no rotativo a 14% ao mês e um empréstimo de 6.000. Qual eu pago primeiro?"

## Aviso

Esta skill é educativa. Ela ajuda a organizar números e mostrar caminhos, mas não é recomendação de investimento nem aconselhamento financeiro individual.

## Licença

[MIT](LICENSE)
