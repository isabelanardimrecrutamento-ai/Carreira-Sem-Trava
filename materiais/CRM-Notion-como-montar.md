# CRM de leads no Notion · Carreira Sem Trava

Baseado na skill `/fs-crm` (pipeline de vendas do PSS), simplificado para quem vende sozinha.

## 1. Importar
1. Baixe o arquivo **CRM-Leads-Carreira-Sem-Trava.csv**.
2. No Notion: **Importar** → **CSV** → escolha o arquivo.
3. Ele vira um **banco de dados** com todas as colunas e 3 linhas de exemplo. Apague os exemplos depois de entender.

## 2. Ajustar o tipo de cada coluna (5 minutos, só uma vez)
Clique no nome da coluna → **Editar propriedade** → **Tipo**:

| Coluna | Tipo no Notion | Opções |
|---|---|---|
| Nome | Título | — |
| **Status** | **Status** (ou Seleção) | Novo lead · Em conversa · Reunião agendada · Reunião feita · Proposta enviada · Follow-up · Fechou · Não fechou · Agora não |
| **Produto de interesse** | Seleção | Mentoria · Consultoria Destrava · Preparação para Entrevista |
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
| Forma de pagamento | Seleção | Pix à vista · Cartão à vista · Cartão parcelado |
| Contrato assinado | Caixa de seleção | — |
| Observações | Texto | — |

## 3. Criar as visualizações (o que deixa o CRM útil)
Clique em **+ Adicionar visualização**:

1. **📋 Funil (Quadro / Board)** agrupado por **Status**. Você arrasta o card do lead de uma coluna para a outra conforme a conversa avança. É a visão principal.
   - Deixe as colunas **na ordem da tabela do item 4** (arraste para reordenar).
   - Em **Propriedades do card**, mostre **Produto de interesse** e **Data do próximo passo**. Assim você vê no próprio card o que está negociando e quando tem que agir.
2. **📅 Agenda (Calendário)** pela **Data do próximo passo**. Mostra o que você precisa fazer em cada dia (reuniões e follow-ups).
3. **🔥 Para hoje (Tabela)** com o filtro: *Data do próximo passo* é **hoje ou antes** e *Status* **não é** Fechou nem Não fechou (o **Agora não** entra, para você não esquecer de chamar de novo). É a sua lista de tarefas comerciais do dia.
4. **✅ Fechados (Tabela)** com o filtro *Status = Fechou*, **agrupada por Produto de interesse**. Some a coluna *Valor fechado* para ver o faturamento de cada produto.

## 4. O que significa cada status (as colunas do kanban, nesta ordem)

| # | Status | Quando usar |
|---|---|---|
| 1 | **Novo lead** | Comentou, mandou mensagem ou aplicou no formulário, e você ainda não respondeu |
| 2 | **Em conversa** | Vocês estão trocando mensagens e você está entendendo a situação dela |
| 3 | **Reunião agendada** | Reunião comercial marcada (preencha a *Data da reunião*) |
| 4 | **Reunião feita** | Já apresentou a solução na reunião, mas ainda não passou o valor |
| 5 | **Proposta enviada** | Já recebeu o valor, na reunião ou por mensagem. Preencha o *Produto de interesse* |
| 6 | **Follow-up** | Ficou de pensar. **Sempre** preencha o *Próximo passo* e a *Data do próximo passo* |
| 7 | **Fechou** ✅ | Pagou. Preencha valor, forma de pagamento, data e contrato |
| 8 | **Não fechou** ❌ | Disse não. Anote o motivo em *Observações* (serve para melhorar a oferta) |
| 9 | **Agora não** 🌱 | Tem interesse, mas não é o momento. Coloque a *Data do próximo passo* para daqui a 30 a 60 dias |

**Não fechou × Agora não:** quem disse *"não, obrigada"* vai para **Não fechou**. Quem disse *"agora não dá"* vai para **Agora não**, porque é alguém para chamar de novo.

**Um card pode mudar de produto.** Se ela pediu a Preparação para Entrevista e depois decidiu pela Mentoria, é só trocar o *Produto de interesse*.

## 5. Rotina (já está no seu checklist semanal)
- **Todo dia:** cadastrar quem entrou em contato e olhar a visão **🔥 Para hoje**.
- **Regra de ouro:** nenhum lead fica sem *Próximo passo* e *Data do próximo passo*, exceto quem já fechou ou disse não.
- **Sexta:** contar quantos leads entraram, quantas reuniões, quantos fecharam. Esses números vão para as métricas do checklist.

## 6. Ao fechar uma venda

**Mentoria:**
- [ ] Status → **Fechou**
- [ ] Valor, forma de pagamento e data do fechamento
- [ ] Contrato enviado e **Contrato assinado** marcado
- [ ] Enviar a mensagem de boas-vindas + Guia de Boas-Vindas + formulário de diagnóstico
- [ ] Agendar a Sessão 1

**Consultoria Destrava ou Preparação para Entrevista:**
- [ ] Status → **Fechou**, com valor, forma de pagamento e data
- [ ] Agendar os encontros
- [ ] Na Preparação para Entrevista: enviar o material com as perguntas e combinar o prazo de devolução
- [ ] Anotar em *Observações* a data limite para abater o valor na Mentoria (30 dias após a compra)
