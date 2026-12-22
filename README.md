# NovaPay — Revisão de Arquitetura e Modelo de Custos na AWS conduzidos com Agentes de IA

**Papel:** Cloud Architect

Projeto prático baseado em um cenário real de fintech: uma revisão de arquitetura de uma plataforma de pagamentos
implantada na minha própria conta AWS, conduzida dirigindo um time de agentes de IA
(Claude Code).

![A arquitetura da plataforma, com o ponto único de falha em vermelho](04-diagrama-novapay-com-o-servidor-legado-em-vermelho.png)

## O problema
A plataforma não tinha documentação de arquitetura: nenhum diagrama, nenhuma decisão registrada, nenhuma ideia do
custo por mês. A CTO (a stakeholder deste cenário) precisava entender como ela funciona, quanto custa e o que pode
quebrar, numa tarde, explicado em uma página.

## O que eu fiz
- Dirigi um time de agentes de função no Claude Code, cada um um arquivo em `.claude/agents/`, com uma memória escrita
  (`CLAUDE.md`).
- Mantive a revisão somente leitura: um hook no repositório (`.claude/settings.json`) bloqueia qualquer comando da AWS
  que mudaria alguma coisa, e eu testei isso.
- Fiz o agente `cloud-architect` descobrir a plataforma a partir da própria conta (a stack do CloudFormation, os
  recursos dela e as tags `project=novapay`) e desenhar tudo como código (Python `diagrams`, ícones reais da AWS, mais
  uma cópia no draw.io), com a fonte de cada caixa.
- Fiz o agente `cost-analyst` montar um modelo de custos com a AWS Price List: preço unitário, uso, total por mês,
  fonte.
- Revisei cada plano antes de aprovar, questionei as conclusões e conferi as evidências.
- Escrevi os achados para a CTO em termos de negócio: uma página, cada número com a sua fonte.

## Resultados
- **Encontrei um ponto único de falha sem documentação:** um servidor EC2 antigo é a única coisa que paga os lojistas
  toda noite às 18:00. Provado com três evidências: [o script de inicialização dele, o agendamento que acorda o
  servidor, cada registro de pagamento].
- **Marquei 3 riscos em vermelho no diagrama:**

| Risco | Quanto custaria para o negócio |
|---|---|
| Nenhum segundo servidor: um ponto único de falha | Se ele cair, nenhum lojista recebe: são cerca de $257 por noite retidos da Bean & Bloom, quase $2.000 em uma semana. |
| Backups parados há 47 dias | Se o disco morrer, perdemos 47 dias de histórico de payouts. As tabelas não têm cópia, e o livro-razão (573 pagamentos, 381 lançamentos) teria que ser refeito à mão. |
| Página de admin e SSH abertos para a internet | Quem invadir controla a máquina que paga os lojistas e pode desviar payouts. A página de admin usa a senha padrão. |

- **Modelo de custos:** cerca de $2,17 por mês no total, pelo preço público da AWS em *********, sem nível gratuito. O que mais pesa: o servidor antigo, cerca de 56% do total ($1,22 por mês), mesmo ficando ligado só 27 minutos por dia.

| Peça | Por mês |
|---|---|
| Disco EBS de 8 GB do servidor antigo (cobrado 24 h por dia) | $0,64 |
| 4 alarmes do servidor antigo | $0,40 |
| 4 alarmes de throttling do DynamoDB | $0,40 |
| Secret `novapay-agent-key` (Secrets Manager) | $0,40 |
| Servidor EC2 t4g.micro antigo (13,5 h por mês) | $0,11 |
| Lambda (API e checagens de status) | $0,11 |
| IP público do servidor antigo | $0,07 |
| Demais peças (S3, CloudFront, API Gateway, DynamoDB, Logs, EventBridge) | $0,04 |
| **Total** | **$2,17** |

- **Entregues:** o diagrama como código, o `PRICES.md` e o `ARCHITECTURE.md` ("Como a NovaPay funciona", uma página
  para a CTO), versionados no GitHub.

## Evidências
| O que mostra | Print |
|---|---|
| O plano do agente e o meu "go" | ![plano](01-plano-e-go.png) |
| Os agentes, o CLAUDE.md e o hook de somente leitura | ![hook](02-agentes-claude-md-hook.png) |
| O hook bloqueando uma mudança | ![bloqueio](03-hook-bloqueia-mudanca.png) |
| A tabela de preços | ![precos](05-precos.png) |
| A página única para a CTO | ![arquitetura](06-architecture-md.png) |

## Como funciona
1. A plataforma roda na minha própria conta AWS (uma stack do CloudFormation).
2. Os agentes têm uma identidade própria e limitada na AWS, somente leitura, mais um hook que bloqueia qualquer mudança.
3. O agente `cloud-architect` descobre e desenha a plataforma; eu reviso o plano dele e aprovo.
4. O agente `cost-analyst` coloca preço; os riscos vão em vermelho; a página única vai para a CTO.

## O que eu aprendi
- Dirigir agentes é dar um pedido fechado (passos numerados, formato da resposta, "planeje e espere o meu OK") e conferir as evidências que eles trazem. Por exemplo, o agente corrigiu as horas do servidor de 30 para 27 minutos por dia, medindo na conta em vez de supor.
- Somente leitura de verdade precisa de duas camadas: uma identidade na AWS com permissões limitadas e um hook que bloqueia qualquer comando que muda algo, mesmo que o agente tente.
- Para a liderança, risco se explica em dinheiro e em dias ("$257 por noite sem pagar", "47 dias sem backup"), e custo se explica pelo que mais pesa: mais da metade da conta é um servidor antigo que fica ligado 27 minutos por dia.

## Tecnologias
AWS (CloudFormation, CloudFront, S3, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, Price List) ·
Python `diagrams` · draw.io · Claude Code · agentes de IA · Git/GitHub

---
Silvio Santa Brigida da Silva · https://www.linkedin.com/in/silviosantabrigida

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
