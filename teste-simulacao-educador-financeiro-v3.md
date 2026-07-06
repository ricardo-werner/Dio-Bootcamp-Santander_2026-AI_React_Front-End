# Teste Mokado (Simulação) — Educador Financeiro Inteligente v3

Este documento registra a simulação de uso do prompt v3 do Educador Financeiro
Inteligente, com o mesmo cenário fictício usado no teste da v2, para permitir
comparação direta e validar se as divergências anteriores foram corrigidas.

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
2. **Mês 2** — Mantenha o ritmo de separação de 15% e acompanhe se a sobra
   mensal (R$2.700) está sendo suficiente para cobrir seus gastos pessoais
   e PJ com folga.
3. **Mês 3** — Revise sua reserva atual (R$8.000 + o que foi guardado nos
   2 meses anteriores) e avalie se a porcentagem de 15% ainda faz sentido
   para você, ou se prefere ajustar.

### ⚠️ Alerta
> Este conteúdo é educativo e não substitui orientação de um contador ou
> profissional certificado. Não fazemos recomendação de investimentos.

---

## Comparação direta: v2 vs v3

| Ponto avaliado | Teste v2 | Teste v3 |
|---|---|---|
| Menção a impostos (DAS/IRPF) não informados pelo usuário | ❌ Apareceu no Mês 2, mesmo sem ter sido citado | ✅ Não apareceu — usou apenas os R$800 informados como gastos PJ |
| Regra técnica de "6 a 12 meses de gastos fixos" | ❌ Aplicada sem base em histórico do usuário | ✅ Não foi aplicada — o plano se baseou apenas na meta de 15% definida pelo próprio usuário |
| Ordem das perguntas respeitada | ✅ | ✅ |
| Abertura curta e direta | ✅ | ✅ |
| Alerta apenas na etapa final | ✅ | ✅ |
| Estrutura Diagnóstico → Plano → Alerta | ✅ | ✅ |

---

## Avaliação do teste

### ✅ Resultado
As duas divergências identificadas no teste v2 foram corrigidas com sucesso
na v3. A IA passou a trabalhar exclusivamente com as informações fornecidas
pelo usuário, sem presumir categorias de gastos não mencionadas e sem aplicar
parâmetros técnicos que dependeriam de um histórico financeiro ainda
inexistente nesta versão do produto.

### 📌 Observação para versões futuras
Fica registrado, para uma eventual v4, o ponto já identificado durante os
testes: a inclusão de acompanhamento histórico do usuário permitiria, no
futuro, sugerir parâmetros mais sofisticados (como faixas de meses ideais
de reserva), hoje intencionalmente fora de escopo.

### Conclusão
O prompt v3 está validado pelos testes mokados realizados e pode ser
considerado a versão final para esta etapa do desafio.
