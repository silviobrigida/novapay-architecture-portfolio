# NovaPay — Revisão de Arquitetura e Modelo de Custos na AWS conduzidos com Agentes de IA

**Papel:** Cloud Architect

Projeto prático baseado em um cenário real de fintech: uma revisão de arquitetura de uma plataforma de pagamentos
implantada na minha própria conta AWS, conduzida dirigindo um time de agentes de IA
(Claude Code).

![A arquitetura da plataforma, com o ponto único de falha em vermelho](novapay.png)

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
| Nenhum segundo servidor: um ponto único de falha | [a sua frase, por ex. se ele cair, nenhum lojista recebe naquela noite] |
| Backups parados há [N] dias (copie o N dos seus achados) | [...] |
| Página de admin e SSH abertos para a internet | [...] |

- **Modelo de custos:** cerca de [$… por mês] no total (copie do seu `architecture/PRICES.md`); o que mais pesa: [o
  servidor antigo, cerca de … do total].

| Peça | Por mês |
|---|---|
| [a peça mais cara] | [$...] |
| [...] | [$...] |
| **Total** | [$...] |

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
- [uma coisa sobre dirigir agentes de IA numa revisão de arquitetura]
- [uma coisa sobre proteções: somente leitura e o hook]
- [uma coisa sobre apresentar riscos e custos para uma liderança]

## Tecnologias
AWS (CloudFormation, CloudFront, S3, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, Price List) ·
Python `diagrams` · draw.io · Claude Code · agentes de IA · Git/GitHub

---
[Seu nome] · [o link do seu LinkedIn]

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
