# 🤖 DIO Agent

Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me) — agora especializado em **cibersegurança defensiva**.

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar, analisar vulnerabilidades com foco defensivo e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## 🛡️ Especialização em Cibersegurança Defensiva

Este repositório é uma evolução do projeto base [`digitalinnovationone/dio-agent`](https://github.com/digitalinnovationone/dio-agent) criada para o Desafio de Projeto da DIO.

### Por que especializar o agente?
Um chat genérico tende a despejar comandos ou código sem entender o cenário. Ao especializar o DIO Agent apenas com arquivos Markdown (sem treinar nenhum modelo), ele passa a agir como um mentor de segurança: **entende o contexto primeiro, separa vulnerabilidade, ameaça e risco, avalia impacto, probabilidade e severidade, e só então orienta a correção defensiva** — sempre para ambientes próprios, de laboratório ou autorizados.

### Arquivos criados e alterados

| Ação | Arquivo | O que foi feito |
| :--- | :--- | :--- |
| Criado | [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) | Roteiro defensivo para triagem de código/servidores, identificação técnica, mapeamento MITRE ATT&CK, classificação de risco e orientação de correção. |
| Criado | [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) | Explicação da skill `vulnerability-analysis` para pessoas. |
| Criado | [`skills/ftp-exposure-detection/SKILL.md`](skills/ftp-exposure-detection/SKILL.md) | Roteiro defensivo para identificar, validar e remediar portas FTP (`20`/`21` e modo passivo) abertas por engano. |
| Criado | [`skills/ftp-exposure-detection/README.md`](skills/ftp-exposure-detection/README.md) | Explicação da skill `ftp-exposure-detection` para pessoas. |
| Criado | [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Base de conhecimento com os 5 pilares: vulnerabilidade, ameaça, risco, Tríade CID e boas práticas, conectados às duas skills. |
| Alterado | [`agent/persona.md`](agent/persona.md) | Adicionada a seção **Postura em cibersegurança** e o limite contra exploits operacionais/payloads de ataque. |
| Alterado | [`AGENTS.md`](AGENTS.md) | Registrados `security-basics.md` na **Base de conhecimento** e as skills `vulnerability-analysis` e `ftp-exposure-detection` na tabela de **Skills**. |
| Alterado | `README.md` | Documentada a especialização, os arquivos alterados, o uso no Google Antigravity e as melhorias escolhidas. |

### Como este projeto foi rodado (Google Antigravity em vez de Hermes)
Embora a aula de referência utilize o **Hermes** no terminal do VS Code, neste projeto o agente foi configurado e executado diretamente no **Google Antigravity**:
1. Abra a pasta do repositório (a que contém o arquivo `AGENTS.md`) como workspace no Google Antigravity.
2. O harness lê automaticamente o `AGENTS.md` e consulta `agent/persona.md`, `agent/knowledge/` e o `SKILL.md` correspondente conforme a necessidade da conversa.
3. Como o projeto segue o padrão aberto `AGENTS.md`, ele continua compatível com o Hermes (basta abrir o terminal dentro da pasta do projeto ao rodá-lo) e com os demais harnesses listados abaixo.

### Melhorias escolhidas
1. **Classificação padronizada de risco:** nas duas skills de segurança, a análise traz uma tabela fixa com **Impacto**, **Probabilidade** e **Severidade**, alinhada à Tríade CID, facilitando comparar cenários.
2. **Skill adicional de infraestrutura (`ftp-exposure-detection`):** além da análise geral de vulnerabilidades (`vulnerability-analysis`), foi criada uma skill dedicada para detectar e remediar portas FTP expostas por engano (e orientar a migração para SFTP/FTPS).

### Evidências e testes de laboratório
Todos os testes devem ser feitos exclusivamente em códigos e servidores próprios ou de laboratório.

- **Análise de código vulnerável (`app.py`):** identificação de SQL Injection (CWE-89), mapeamento MITRE ATT&CK (T1190), correção com consulta parametrizada e nova varredura confirmando a mitigação.
- **Triagem de cenário:** validação de que o agente faz perguntas de contexto (exposição, isolamento, acesso/firewall) antes de sugerir comandos em um ambiente de laboratório ou alerta de porta FTP.

*(Adicione seus prints nesta seção antes de submeter, se desejar.)*

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity** (usado neste projeto), que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
| :--- | :--- |
| **Google Antigravity (usado neste projeto)** | https://antigravity.google/docs |
| **Claude Code** | https://code.claude.com/docs |
| **Codex** | https://developers.openai.com/codex |
| **OpenCode** | https://opencode.ai/docs |
| **Hermes** | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:
- **Com Git:** no terminal, rode `git clone https://github.com/igormel0/novas-skills-dio.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md`. O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO especializado em cibersegurança defensiva.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
| :--- | :--- | :--- |
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) (`vulnerability-analysis`) | Faz triagem defensiva de código e ambientes expostos, classifica risco (impacto, probabilidade e severidade), mapeia no MITRE ATT&CK e orienta correções | "Analise este `app.py` e me diga se há alguma falha de segurança." |
| [Detecção de exposição FTP](skills/ftp-exposure-detection/SKILL.md) (`ftp-exposure-detection`) | Ajuda a auditar e corrigir portas FTP (ex.: porta 21) abertas por engano em servidores ou laboratórios | "Acho que deixei a porta 21 do FTP aberta no meu servidor de laboratório, me ajuda a checar?" |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

### 🗺️ Plano de estudos

```text
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

### 🔓 Destravar desafio

```text
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

### 🛡️ Análise de vulnerabilidades

```text
Quero fazer uma análise defensiva de segurança.
- Cenário: [ex: código app.py ou servidor Ubuntu de laboratório]
- Código ou descrição do ambiente: [cole o trecho ou descreva o que está exposto]
- O que quero saber: falha, risco (impacto/probabilidade/severidade) e correção segura.
```

### 🔍 Verificação de porta FTP exposta

```text
Acho que deixei uma porta FTP aberta por engano no meu servidor de laboratório.
- Ambiente: [ex: VM Ubuntu local / nuvem]
- O que observei: [ex: alerta de firewall ou porta 21 aparecendo ativa]
Me ajuda a confirmar e corrigir de forma segura.
```

### 💡 Explicar conceito

```text
Me explica o conceito de [ex: API, laço de repetição, herança, Tríade CID].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

### 🧭 Caminho AI Builder

```text
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

---

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o `.zip`, baixe de novo.

---

## 🗂️ Estrutura do repositório

```text
dio-agent/
├── README.md                              Este guia
├── AGENTS.md                              Definição do agente (lida pelo harness)
├── CLAUDE.md                              Atalho para o Claude Code
├── agent/
│   ├── persona.md                         Personalidade, tom e postura em cibersegurança
│   └── knowledge/
│       ├── dio-platform.md                Contexto sobre a plataforma DIO
│       ├── learning-experiences.md        Experiências educacionais da DIO
│       └── security-basics.md             Fundamentos de cibersegurança (5 pilares)
├── skills/
│   ├── README.md                          Como funcionam e como criar skills
│   ├── ai-builder-path/
│   ├── explain-concept/
│   ├── ftp-exposure-detection/
│   │   ├── SKILL.md
│   │   └── README.md
│   ├── portfolio-review/
│   ├── study-plan/
│   ├── unblock-challenge/
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md
│   │   └── README.md
│   └── web-search/
└── docs/
    ├── glossary.md                        Glossário de termos
    └── youcom-mcp.md                      Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO e, neste repositório, foi evoluído para apoiar o aprendizado prático de cibersegurança defensiva.

Bons estudos, e vem com a gente. 🚀
