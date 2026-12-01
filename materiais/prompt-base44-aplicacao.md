# Pedido para o Base44: formulário de aplicação + painel de leads

Cole o texto abaixo no Base44.

```
Quero criar um app chamado "Carreira Sem Trava — Aplicação" para a minha mentoria individual de recolocação profissional. Ele tem 3 partes: um formulário público de aplicação, uma página de confirmação e um painel privado só para mim, com a lista de leads.

=== IDENTIDADE VISUAL ===
- Cores: preto #0E0E0C (fundo principal), creme #F6EFE6 (fundo claro e textos sobre o preto), nude #E6D5C0 (destaques), verde musgo #353A23 e #4B5233 (botões), oliva #7D8452 (detalhes).
- Fontes: Playfair Display para títulos e Manrope para textos (Google Fonts).
- Estilo elegante e minimalista, com cantos arredondados e bastante espaço em branco.
- Mobile first: a maioria das pessoas vai abrir pelo celular (Instagram e LinkedIn).
- Botões em verde musgo com texto creme.

=== PARTE 1: FORMULÁRIO PÚBLICO DE APLICAÇÃO ===
Topo da página:
- Título: "Aplique para a Mentoria Carreira Sem Trava"
- Subtítulo: "Leva 3 minutos. Quero entender o seu momento para ver se a mentoria faz sentido pra você."

Perguntas (todas obrigatórias, exceto quando indicado):
1. Nome completo (texto)
2. WhatsApp com DDD (telefone, com validação de formato brasileiro)
3. E-mail (e-mail, com validação)
4. Link do seu perfil no LinkedIn (URL; opcional)
5. Hoje você está: (escolha única)
   - Desempregado(a)
   - Empregado(a), mas quero mudar de empresa
   - Empregado(a), mas quero mudar de área
6. Há quanto tempo você está buscando uma nova vaga? (escolha única)
   - Menos de 1 mês / 1 a 3 meses / 3 a 6 meses / 6 meses a 1 ano / Mais de 1 ano
7. Qual cargo e área você busca? (texto curto)
8. O que mais te trava hoje? (múltipla escolha)
   - Currículo / LinkedIn / Entrevista / Organização e constância na busca / Confiança
9. Quantos currículos você enviou no último mês? E quantas entrevistas teve? (texto curto)
10. A mentoria custa R$ 1.497 à vista no Pix ou 10x de R$ 174 no cartão. Se fizer sentido na nossa conversa, você está em condições de investir agora? (escolha única)
   - Sim, à vista
   - Sim, parcelado
   - Não neste momento
11. Caixa de seleção obrigatória: "Concordo que meus dados sejam usados apenas para que a Isabela entre em contato comigo sobre a mentoria, conforme a LGPD."

Botão de envio: "Enviar minha aplicação"

=== PARTE 2: PÁGINA DE CONFIRMAÇÃO ===
Depois do envio, mostrar:
- Título: "Aplicação recebida! 🎉"
- Texto: "Obrigada por compartilhar o seu momento. Em até 48 horas eu te chamo no WhatsApp para uma conversa de 20 minutos, para vermos juntos se a mentoria faz sentido pra você. — Isabela"

=== PARTE 3: PAINEL PRIVADO DE LEADS (SÓ PARA MIM) ===
- Acesso SOMENTE com login, e somente para a administradora (eu). Ninguém mais pode ver as respostas.
- Lista de todas as aplicações, da mais recente para a mais antiga, mostrando: data, nome, WhatsApp, situação, tempo de busca, o que trava e a resposta sobre o investimento.
- Ao clicar num lead, ver todas as respostas completas.
- Botão para abrir o WhatsApp do lead direto (link wa.me com o número).
- Campo de STATUS para cada lead, que eu posso alterar:
  Nova aplicação → Contato feito → Conversa agendada → Proposta enviada → Fechou → Não fechou
- Campo de anotações livres em cada lead.
- Filtros por status, por situação (desempregado ou empregado) e pela resposta sobre o investimento.
- Contadores no topo: total de aplicações, aplicações desta semana, conversas agendadas e fechamentos.

=== AVISO DE NOVA APLICAÇÃO ===
- A cada nova aplicação, enviar um e-mail automático para isabelanardim.recrutamento@gmail.com com o nome, o WhatsApp e as respostas principais do lead.

=== IMPORTANTE ===
- Os dados das aplicações são pessoais: proteja o painel e o banco de dados para que só a administradora tenha acesso.
- Não mostrar nenhuma resposta de outras pessoas no formulário público.
```

---

## Depois que o Base44 criar, teste antes de divulgar

- [ ] Preencha o formulário pelo celular, como se fosse um lead
- [ ] Confira se o **e-mail de aviso chegou** (veja também a caixa de spam)
- [ ] Confira se a aplicação apareceu no painel
- [ ] Abra o link do formulário numa **janela anônima** e verifique que **não dá para ver o painel** sem login
- [ ] Mude o status de um lead e veja se fica salvo
- [ ] Apague as aplicações de teste
- [ ] Coloque o link do formulário nos botões da página de vendas e na bio
