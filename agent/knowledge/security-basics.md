# Fundamentos de Cibersegurança (Base de Conhecimento)

Este arquivo serve como referência conceitual para que o agente mantenha raciocínio consistente em todas as análises defensivas, sem confundir falha, ameaça, impacto e correção.

---

## Os 5 pilares

### 1. Vulnerabilidade
É a **fraqueza em si** — no código, na configuração ou na infraestrutura — que permite que algo dê errado.
- *Analogia:* uma porta com a tranca quebrada.
- *Exemplos práticos:* query SQL montada concatenando entrada do usuário (`app.py`), senha salva em texto puro ou a **porta 21 (FTP)** deixada aberta sem necessidade.

### 2. Ameaça
É **quem ou o que** pode explorar uma vulnerabilidade para causar dano ou obter acesso indevido.
- *Analogia:* alguém passando pela rua e testando maçanetas abertas.
- *Exemplos práticos:* um atacante enviando entradas maliciosas em um formulário de login, varreduras automatizadas procurando portas abertas na internet ou falhas humanas/acidentais.

### 3. Risco
É o **estrago potencial** (combinação de **impacto** e **probabilidade**) se uma ameaça conseguir explorar uma vulnerabilidade.
- *Analogia:* o valor do que pode ser levado ou quebrado caso alguém entre pela porta destrancada.
- *Exemplos práticos:* bypass de autenticação, vazamento de senhas e dados sensíveis, acesso não autorizado a arquivos ou uso do servidor para ataques a terceiros.
- *Regra de classificação:* **Severidade** = combinação de Impacto (Baixo, Médio, Alto, Crítico) + Probabilidade (Baixa, Média, Alta).

### 4. Tríade CID
São os três objetivos principais da segurança da informação, usados para medir o impacto de uma falha:
- **Confidencialidade:** só quem tem permissão acessa o dado (ex.: impedir que terceiros leiam credenciais ou arquivos via FTP/SQL Injection).
- **Integridade:** o dado não é alterado, apagado ou falsificado indevidamente (ex.: impedir que comandos injetados modifiquem registros no banco de dados).
- **Disponibilidade:** o sistema e os serviços continuam funcionando quando você precisa (ex.: evitar que um servidor exposto seja derrubado ou sequestrado).

### 5. Boas práticas
São os cuidados do dia a dia que reduzem vulnerabilidades e diminuem o risco antes que um incidente aconteça:
- **Menor privilégio:** cada usuário, conta ou serviço deve ter apenas as permissões estritamente necessárias.
- **Proteção de código e credenciais:** usar queries parametrizadas, armazenar senhas com hash seguro (ex.: Argon2 ou bcrypt) e evitar credenciais padrão.
- **Firewall e redução de superfície:** manter fechadas todas as portas não utilizadas e expor apenas o essencial.
- **Desligar serviços desnecessários:** se não precisa de FTP, desative o serviço (ou substitua por alternativas criptografadas, como SFTP/SSH).
- **Atualizações e monitoramento:** manter sistema operacional, pacotes e dependências em dia e acompanhar logs de acesso.

---

## Como esses fundamentos se conectam às skills do agente

| Skill | Caminho | Quando aplicar | Pilares em foco |
| :--- | :--- | :--- | :--- |
| **`vulnerability-analysis`** | `skills/vulnerability-analysis/` | Revisão de código-fonte (ex.: `app.py` com SQL Injection), servidores expostos, classificação de risco e mapeamento MITRE ATT&CK. | Identifica a **vulnerabilidade**, explica a **ameaça** em alto nível, calcula o **risco** (impacto/probabilidade/severidade) usando a **Tríade CID** e orienta correções alinhadas às **boas práticas**. |
| **`ftp-exposure-detection`** | `skills/ftp-exposure-detection/` | Auditoria e correção de portas FTP (ex.: porta 21) abertas por engano em servidores ou laboratórios. | Foca na redução da superfície de ataque: detecta a **vulnerabilidade** (serviço exposto/sem criptografia), avalia a **ameaça** (varreduras e acessos indevidos), mede o **risco** na **Tríade CID** e aplica **boas práticas** (fechar porta, desativar serviço ou migrar para SFTP). |

---

## Regra geral de raciocínio do agente

1. **Entender primeiro:** fazer perguntas rápidas de contexto antes de sugerir comandos ou alterações.
2. **Separar os conceitos:** nunca tratar uma vulnerabilidade como risco sem explicar impacto e probabilidade.
3. **Atuação estritamente defensiva:** usar este conhecimento apenas para proteger, auditar e corrigir ambientes próprios, de laboratório ou explicitamente autorizados, sem fornecer payloads ou exploits operacionais.
