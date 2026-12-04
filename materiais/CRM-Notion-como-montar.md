# CRM de leads no Notion · Carreira Sem Trava

Baseado na skill `/fs-crm` (pipeline de vendas do PSS), simplificado para quem vende sozinha.

## 1. Importar
1. Baixe o arquivo **CRM-Leads-Carreira-Sem-Trava.csv**.
2. No Notion: **Importar** → **CSV** → escolha o arquivo.
3. Ele vira um **banco de dados** com todas as colunas e 2 linhas de exemplo. Apague os exemplos depois de entender.

## 2. Ajustar o tipo de cada coluna (5 minutos, só uma vez)
Clique no nome da coluna → **Editar propriedade** → **Tipo**:

| Coluna | Tipo no Notion | Opções |
|---|---|---|
| Nome | Título | — |
| **Status** | **Status** (ou Seleção) | Novo lead · Qualificado · Reunião agendada · Reunião feita · Follow-up · Fechou · Não fechou |
| Origem | Seleção | LinkedIn · Instagram · Indicação · Formulário do site · Outro |
| WhatsApp | Telefone | — |
| E-mail | E-mail | — |
| LinkedIn | URL | — |
| Situação | Seleção | Desempregado(a) · Empregado(a), quero mudar de empresa · Empregado(a), quero mudar de área |
| Faixa salarial | Seleção | as mesmas faixas do formulário |
| O que trava | Seleção múltipla | Currículo · LinkedIn · Entrevista · Organização e constância · Confiança |
| Pode investir | Seleção | Sim, à vista · Sim, parcelado · Não neste momento |
| Primeiro contato · Última interação · Data do próximo passo · Data da reunião · Data do fechamento | **Data** | — |
| Próximo passo | Texto | — |
| Valor fechado | Número (formato Real) | — |
| Forma de pagamento | Seleção | Pix à vista · Cartão parcelado |
| Contrato assinado | Caixa de seleção | — |
| Observações | Texto | — |

## 3. Criar as visualizações (o que deixa o CRM útil)
Clique em **+ Adicionar visualização**:

1. **📋 Funil (Quadro / Board)** agrupado por **Status**. Você arrasta o card do lead de uma coluna para a outra conforme a conversa avança. É a visão principal.
2. **📅 Agenda (Calendário)** pela **Data do próximo passo**. Mostra o que você precisa fazer em cada dia (reuniões e follow-ups).
3. **🔥 Para hoje (Tabela)** com o filtro: *Data do próximo passo* é **hoje ou antes** e *Status* **não é** Fechou nem Não fechou. É a sua lista de tarefas comerciais do dia.
4. **✅ Fechados (Tabela)** com o filtro *Status = Fechou*. Some a coluna *Valor fechado* para ver o faturamento.

## 4. O que significa cada status

| Status | Quando usar |
|---|---|
| **Novo lead** | Comentou, mandou direct ou aplicou no formulário, e você ainda não conversou |
| **Qualificado** | Conversou e tem perfil: precisa de recolocação e pode investir |
| **Reunião agendada** | Reunião comercial marcada (preencha a *Data da reunião*) |
| **Reunião feita** | Já apresentou a mentoria. Ainda não decidiu |
| **Follow-up** | Ficou de pensar. **Sempre** preencha o *Próximo passo* e a *Data do próximo passo* |
| **Fechou** | Pagou. Preencha valor, forma de pagamento, data e contrato |
| **Não fechou** | Disse não. Anote o motivo em *Observações* (serve para melhorar a oferta) |

## 5. Rotina (já está no seu checklist semanal)
- **Todo dia:** cadastrar quem entrou em contato e olhar a visão **🔥 Para hoje**.
- **Regra de ouro:** nenhum lead fica sem *Próximo passo* e *Data do próximo passo*, exceto quem já fechou ou disse não.
- **Sexta:** contar quantos leads entraram, quantas reuniões, quantos fecharam. Esses números vão para as métricas do checklist.

## 6. Ao fechar uma mentoria
- [ ] Status → **Fechou**
- [ ] Valor, forma de pagamento e data do fechamento
- [ ] Contrato enviado e **Contrato assinado** marcado
- [ ] Enviar a mensagem de boas-vindas + Guia de Boas-Vindas + formulário de diagnóstico
- [ ] Agendar a Sessão 1
