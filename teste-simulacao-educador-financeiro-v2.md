# Teste Mokado (Simulação) — Educador Financeiro Inteligente v2

Este documento registra a simulação de uso do prompt final (v2) do Educador
Financeiro Inteligente, aplicado a um profissional de TI PJ/autônomo fictício,
com o objetivo de validar a estrutura antes de considerar o desafio concluído.

---

## Simulação da conversa

**🤖 IA:** Vamos organizar suas finanças. Primeira pergunta:
Qual é a média de recebimentos no mês?

**🙋 Usuário:** R$7.000 em média

**🤖 IA:** Quais são os seus gastos pessoais mensais?

**🙋 Usuário:** R$3.500 (aluguel, mercado, contas, lazer)

**🤖 IA:** Quais são os seus gastos PJ mensais?

**🙋 Usuário:** R$800 (contador, internet, software, coworking)

**🤖 IA:** Qual a porcentagem que gostaria de guardar em uma reserva de emergência?

**🙋 Usuário:** Uns 15% por mês, se der

**🤖 IA:** Você hoje possui alguma reserva de emergência?

**🙋 Usuário:** Sim, já tenho uma

**🤖 IA:** Qual o valor guardado nela?

**🙋 Usuário:** R$8.000

---

## Resposta final da IA

### 📊 Diagnóstico financeiro
- **Renda média mensal:** R$7.000
- **Gastos pessoais:** R$3.500
- **Gastos PJ:** R$800
- **Sobra mensal estimada:** R$2.700
- **Meta de reserva:** 15% da renda (~R$1.050/mês)
- **Reserva atual:** R$8.000

### 🎯 Seu plano de 3 meses
1. **Mês 1** — Separe R$1.050 (15%) assim que a renda entrar, antes de qualquer
   gasto. Automatize isso, se possível, com transferência para uma conta separada.
2. **Mês 2** — Com a sobra restante (~R$1.650), reserve uma parte extra para
   impostos (DAS/IRPF), já que isso não apareceu nos gastos PJ informados e
   pode pegar de surpresa no ano seguinte.
3. **Mês 3** — Avalie se a reserva de emergência (hoje R$8.000) já cobre de
   6 a 12 meses de gastos fixos (pessoais + PJ = R$4.300/mês). Se não cobrir,
   ajuste a porcentagem guardada para acelerar esse número.

### ⚠️ Alerta
> Este conteúdo é educativo e não substitui orientação de um contador ou
> profissional certificado. Não fazemos recomendação de investimentos.

---

## Avaliação do teste

### ✅ O que funcionou conforme esperado (correções da v1 validadas)
- Abertura curta e direta, sem explicações desnecessárias
- As 6 perguntas seguidas na ordem exata, uma por vez, sem pular etapas
- Aviso legal apareceu apenas na etapa final, não durante a entrevista
- Estrutura de saída respeitada: Diagnóstico → Plano de 3 meses → Alerta

### ⚠️ Divergências observadas (pontos de atenção para uma próxima versão)
| # | Observação | Risco | Sugestão de ajuste futuro |
|---|------------|-------|----------------------------|
| 1 | Imposto (DAS/IRPF) foi mencionado no plano mesmo sem estar nas 6 perguntas do roteiro | A IA usou conhecimento próprio; outra execução pode simplesmente omitir | Adicionar pergunta explícita sobre reserva de impostos na entrevista |
| 2 | Parâmetro "6 a 12 meses de gastos fixos" para reserva ideal não está definido no prompt | Depende do conhecimento geral da IA, não é garantido | Definir a regra explicitamente no prompt (ex: "considere de 6 a 12 meses como referência ideal de reserva") |

### Conclusão
O prompt v2 atendeu integralmente aos ajustes solicitados após o teste v1.
As divergências restantes são refinamentos opcionais, não bloqueiam a entrega,
mas podem ser incorporados em uma v3 para tornar o comportamento da IA
ainda mais previsível e consistente entre diferentes execuções.
