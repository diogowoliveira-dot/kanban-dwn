# DWV — Funil de Relacionamento com Corretores

## Especificação Completa do Projeto

**Versão:** 1.0
**Data:** Abril 2026
**Autor:** Diogo Westphal de Oliveira — DWV

---

## 1. Contexto e Propósito

A DWV é uma aceleradora comercial para incorporadoras. Sua plataforma conecta incorporadoras a corretores do mercado imobiliário, tratando o corretor como cliente (não como vendedor interno).

Este projeto define o **Funil de Relacionamento** — um modelo cíclico de classificação e engajamento de corretores parceiros. Diferente de um funil de vendas tradicional (entrada → processamento → saída), o funil de relacionamento se **retroalimenta**: corretores sobem de classificação por engajamento e descem por inatividade. O objetivo é maximizar a **Taxa de Engajamento (TE)** e, consequentemente, propostas geradas e vendas fechadas.

O projeto serve dois propósitos:
- **Apresentação comercial** para incorporadoras entenderem a metodologia DWV
- **Estudo interno** para definir processos, métricas e programa de fidelidade

---

## 2. Classificação de Corretores (Fases do Kanban)

O kanban é organizado da esquerda (frio) para a direita (quente):

### 2.1. Bronze (mais frio)
- **Definição:** Corretor cadastrado na base que NÃO fez nenhuma ação com os produtos da incorporadora nos últimos 3 meses.
- **Características:** Sem vendas, sem compartilhamentos, sem interações recentes.
- **Responsável:** Automação (WhatsApp API, Stories in-app, email marketing).
- **Objetivo:** Provocar uma primeira ação para mover ao Gatilho de Saída.

### 2.2. Gatilho de Saída
- **Definição:** Corretor Bronze que realizou qualquer ação de engajamento. Está na fila aguardando contato humano do executivo de vendas.
- **Características:** Fez pelo menos 1 ação (compartilhou imóvel, solicitou tabela, confirmou evento, iniciou conversa, etc.), mas ainda não foi qualificado pelo executivo.
- **Responsável:** Executivo de vendas da incorporadora.
- **Objetivo:** Executivo faz contato pessoal, qualifica e classifica como Prata.
- **Regra de degradação:** Se o executivo não fez contato em 7 dias OU o corretor não respondeu, volta para Bronze.

### 2.3. Prata
- **Definição:** Corretor que está compartilhando produtos da incorporadora nos últimos 3 meses, mas ainda NÃO vendeu.
- **Características:** Engajado ativamente — compartilha, acessa tabelas, participa de eventos. Pode ter propostas geradas mas sem fechamento.
- **Responsável:** Executivo de vendas + Operadora de Parcerias.
- **Objetivo:** Fechar a primeira venda para subir a Ouro.
- **Regra de degradação:** Sem nenhuma ação nos últimos 3 meses → volta para Bronze.

### 2.4. Ouro
- **Definição:** Corretor que já vendeu produtos da incorporadora E está compartilhando seus produtos nos últimos 3 meses.
- **Características:** Performou vendas, gera propostas, é ativo no app. É o corretor que gera resultado financeiro direto.
- **Responsável:** Executivo de vendas + Operadora + Gerência/Diretoria.
- **Objetivo:** Manter ativo e fidelizado; encaminhar para Seleto se aplicável.
- **Regra de degradação:** Para de compartilhar produtos por 3+ meses → cai para Prata (perde status mas mantém histórico de vendas).

### 2.5. Seleto (mais quente)
- **Definição:** Corretores do banco de dados da comunidade DWV que comprovam vendas de incorporadoras. São corretores com histórico comprovado em toda a rede DWV (não apenas de uma incorporadora específica).
- **Características:** Alto histórico de vendas, corretores de referência no mercado. Eventualmente entram na fase de entrada por estarem fazendo ação com produtos de uma incorporadora específica, mas são reconhecidos pelo nível Ouro automaticamente.
- **Responsável:** Diretoria + Operadora.

---

## 3. Ações de Engajamento Rastreadas

Estas são as ações que o corretor pode realizar e que servem como indicadores de engajamento:

1. Confirmou presença em evento
2. Integrou imóvel
3. Solicitou acesso à tabela de vendas
4. Iniciou conversa
5. Criou proposta
6. Criou autorização de vendas
7. Registrou uma pontuação de venda
8. Compartilhou imóvel
9. Lead externo
10. Solicitou o cadastro da tabela de vendas
11. Top corretores

Qualquer uma dessas ações, quando realizada por um corretor Bronze, ativa o Gatilho de Saída automaticamente.

---

## 4. Regras de Retroalimentação (Movimentação entre Fases)

### Subida (esquerda → direita):
- **Bronze → Gatilho:** Corretor faz qualquer ação da lista acima. Automação detecta e move para fila do executivo.
- **Gatilho → Prata:** Executivo de vendas faz contato pessoal e classifica o corretor como engajado.
- **Prata → Ouro:** Corretor fecha sua primeira venda e continua compartilhando nos últimos 3 meses.
- **Ouro → Seleto:** Corretor com vendas comprovadas no banco de dados geral da comunidade DWV.

### Descida (direita → esquerda):
- **Ouro → Prata:** Para de compartilhar produtos por 3+ meses.
- **Prata → Bronze:** Sem nenhuma ação nos últimos 3 meses. Volta para base fria.
- **Gatilho → Bronze:** Executivo não fez contato em 7 dias ou corretor não respondeu.

---

## 5. Métricas Principais

### Taxa de Engajamento (TE)
```
TE = (Ouro + Prata) / Base Total × 100
```
Mede o percentual de corretores efetivamente engajados. É a métrica central do funil.

### Taxa de Ativação (TA)
```
TA = Gatilho / (Bronze + Gatilho) × 100
```
Mede a eficiência da automação em provocar a primeira ação do corretor frio.

### Conversão Engajado → Proposta
```
Conv. E→P = Corretores com proposta (Ouro+Prata+Seleto) / Total de engajados (Ouro+Prata) × 100
```

### Conversão Proposta → Venda
```
Conv. P→V = Corretores com venda / Corretores com proposta × 100
```

### Métricas complementares visíveis:
- Base total de corretores
- Total de propostas geradas
- Total de vendas fechadas
- VGV total (Valor Geral de Vendas)
- Quantidade de corretores no Gatilho de Saída (aguardando executivo)

---

## 6. Calculadora Reversa

A calculadora usa as taxas reais do kanban para responder: **"Se eu quero X vendas, quantos corretores preciso engajar?"**

### Por Unidades Vendidas
Entrada: Meta de vendas (unidades)
Cálculos:
```
Propostas necessárias = Meta / Conv. Proposta→Venda
Corretores engajados necessários = Propostas necessárias / Conv. Engajado→Proposta
Base total necessária = Corretores engajados / TE
```

### Por VGV
Entradas: Meta VGV (R$) + Ticket médio (R$)
Cálculos:
```
Unidades necessárias = Meta VGV / Ticket médio
(depois segue a mesma lógica acima)
```

---

## 7. Programa de Fidelidade

### 7.1. Benefícios Ouro

**Condições Comerciais:**
- Preços e condições diferenciados mensais — tabela exclusiva que só o Ouro acessa (EXCLUSIVO OURO)
- Acesso antecipado a lançamentos — recebe tabela antes de qualquer outra classificação
- Comissão acima de mercado — percentual diferenciado como reconhecimento pela performance

**Relacionamento:**
- Contato direto com gerência/diretoria — relacionamento preferencial sem intermediários (EXCLUSIVO OURO)
- Prioridade de atendimento — SLA diferenciado nos canais de suporte
- Auxílio na jornada de atendimento — especialistas no produto da incorporadora ajudam no fechamento (EXCLUSIVO OURO)

**Proteção & Capacitação:**
- Cliente fidelizado — mesmo que o cliente busque comprar diretamente sem o corretor, a comissão do corretor está resguardada (EXCLUSIVO OURO)
- Treinamentos com especialistas — tráfego pago, técnicas de vendas, conteúdo avançado

**Experiência:**
- Acesso preferencial a eventos com identificação Parceiro Ouro

### 7.2. Benefícios Prata

**Relacionamento:**
- Atendimento prioritário com os executivos de parcerias da incorporadora

**Experiência:**
- Acesso preferencial a eventos com identificação Parceiro Prata

**Capacitação:**
- Treinamentos via webinares com especialistas — sobre produtos da incorporadora, técnicas de vendas, tráfego pago, legislação e mais

### 7.3. Perda de Status

- **Ouro → Prata:** Perde tabela exclusiva, comissão diferenciada, contato direto com diretoria, proteção de cliente fidelizado e auxílio de especialistas. Mantém atendimento prioritário e webinares.
- **Prata → Bronze:** Perde todos os benefícios. Sem atendimento prioritário, sem eventos, sem treinamentos. Volta para a base fria — só recebe comunicação automatizada.

A classificação é reavaliada a cada 3 meses. Critério objetivo: ações realizadas no app e vendas comprovadas.

---

## 8. Ações de Ativação do Bronze (Gatilhos de Saída)

Ações que a incorporadora/Operadora pode executar para provocar a primeira interação do corretor Bronze:

1. **Tabela Zero / Pré-lançamento exclusivo** — disparar via WhatsApp API escassez + vantagem competitiva. Corretor que solicita acesso à tabela = Gatilho de Saída.
2. **Lead qualificado direcionado** — gerar leads via Meta Ads e oferecer diretamente a corretores Bronze da região. Resposta = Gatilho de Saída.
3. **Convite para evento presencial ou online** — evento de produto (café com incorporadora, tour no decorado, live de lançamento). Confirmação de presença = Gatilho de Saída.
4. **Campanha de reativação com prazo** — mensagem de atualização de base com deadline. Acesso ao app ou tabela dentro do prazo = Gatilho de Saída.
5. **Ranking / Top Corretores da região** — Stories e WhatsApp mostrando ranking. Qualquer ação subsequente = Gatilho de Saída.
6. **Conteúdo de Tese de Investimento segmentado** — recorte de dados de valorização enviado via WhatsApp com link pro app. Ação subsequente = Gatilho de Saída.
7. **Integração de imóvel facilitada** — oferta de integração direta nos portais (Viva Real, Zap). Integração realizada = Gatilho de Saída.

Princípio: nenhuma depende do corretor "querer se engajar." Cada uma cria situação onde a inação tem custo (perde lead, perde acesso, perde vantagem) ou a ação tem benefício imediato (recebe lead, recebe tabela exclusiva, integra portfólio).

---

## 9. Distribuição Exemplo (300 corretores)

Para fins de demonstração e testes, o projeto gera 300 corretores com distribuição realista:

| Fase | Quantidade | Percentual | Perfil |
|------|-----------|------------|--------|
| Seleto | 15 | 5% | 5-16 propostas, 2-7 vendas, VGV alto, 6-9 ações |
| Ouro | 36 | 12% | 2-9 propostas, 1-4 vendas, VGV médio-alto, 4-7 ações |
| Prata | 60 | 20% | ~40% com 1-3 propostas, sem vendas, 2-4 ações |
| Gatilho | 30 | 10% | Sem propostas, sem vendas, exatamente 1 ação (o gatilho) |
| Bronze | 159 | 53% | Sem propostas, sem vendas, 0 ações |
| **Total** | **300** | **100%** | |

Nomes gerados combinando 100 primeiros nomes + 50 sobrenomes brasileiros, distribuídos entre 30 imobiliárias com nomes do litoral catarinense.

---

## 10. Identidade Visual

- **Fundo:** Sempre preto (#000 ou #080808)
- **Textos:** Branco e vermelho
- **Cor primária:** Vermelho DWV #E8392A
- **Cores das fases:**
  - Bronze: #CD7F32
  - Gatilho de Saída: #FF6B35
  - Prata: #C0C0C0
  - Ouro: #FFD700
  - Seleto: #E8392A (vermelho DWV)
- **Fontes:** Outfit (display) + Space Mono (dados/métricas)
- **Logo DWV:** Dado vermelho com 3 bolinhas brancas, fundo arredondado vermelho

---

## 11. Estrutura Técnica do Protótipo

O protótipo é um arquivo HTML único (`dwv-kanban-funil-relacionamento.html`) com 4 abas:

### Aba 1 — Kanban
- 5 colunas com drag & drop funcional
- Cards com nome, imobiliária, tags de ações, métricas (propostas, vendas, VGV)
- Badge "⏳ Aguardando executivo" nos cards do Gatilho
- Botões: adicionar corretor, carregar 300 exemplos, limpar tudo
- Regras de retroalimentação documentadas abaixo do board

### Aba 2 — Funil & Métricas
- 7 cards de métricas (Base Total, TE, Gatilho, Propostas, Vendas, Conv. E→P, Conv. P→V)
- Funil visual com largura proporcional à quantidade por fase
- Labels entre fases indicando responsável (automação, executivo, venda)
- Setas ▲ indicando retroalimentação
- Sidebar com distribuição de ações por frequência (barras horizontais)

### Aba 3 — Calculadora Reversa
- 4 cards de taxas atuais (TE, Taxa Ativação, Conv. E→P, Conv. P→V)
- Calculadora por Unidades: entrada meta → saída propostas/engajados/base necessários
- Calculadora por VGV: entrada meta VGV + ticket → mesma lógica
- Explicação das fórmulas

### Aba 4 — Programa de Fidelidade
- 2 cards lado a lado (Ouro vs Prata)
- Benefícios organizados por categoria com ícones
- Badges "EXCLUSIVO OURO" nos itens diferenciados
- CTA "Quer ser Ouro?" no card Prata
- Seção "O que acontece quando perde o status"
- Nota de reavaliação trimestral

---

## 12. Glossário

| Termo | Definição |
|-------|-----------|
| TE | Taxa de Engajamento — (Ouro + Prata) / Base Total × 100 |
| TA | Taxa de Ativação — Gatilho / (Bronze + Gatilho) × 100 |
| VGV | Valor Geral de Vendas — soma do valor de todas as unidades vendidas |
| Tabela Zero | Tabela de preços exclusiva para pré-lançamento, disponível apenas para Ouro |
| Operadora | Operadora de Parcerias DWV — implementa a metodologia de gestão do canal |
| Gatilho de Saída | Fase intermediária entre Bronze e Prata — corretor que fez ação e aguarda contato humano |
| Retroalimentação | Característica central do funil — corretores sobem por engajamento e descem por inatividade |
| House do Mercado | Metodologia DWV — aplica inteligência de gestão de equipe interna ao canal de parceiros externos |

---

*Documento gerado para servir como referência no Claude Code e em processos internos da DWV.*
