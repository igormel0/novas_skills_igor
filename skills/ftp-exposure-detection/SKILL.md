---
name: ftp-exposure-detection
description: Roteiro defensivo para ajudar usuários a identificar, validar e remediar portas FTP (20/21 e modo passivo) abertas erroneamente em servidores próprios ou de laboratório.
---

# Detecção de Portas FTP Expostas (`ftp-exposure-detection`)

## Quando usar

Use esta skill sempre que o usuário:
- Suspeitar que uma porta FTP (geralmente `21/TCP`, `20/TCP` ou faixas de modo passivo) esteja aberta por engano em um servidor ou laboratório.
- Pedir ajuda para auditar serviços de transferência de arquivos em texto claro (FTP vs. SFTP/FTPS).
- Relatar um alerta de firewall, scanner de rede ou provedor em nuvem apontando exposição de FTP.

## Processo passo a passo

### 1. Triagem e contexto (antes de sugerir comandos)
Antes de recomendar qualquer comando de varredura ou bloqueio, faça de 2 a 3 perguntas objetivas:
- **Autorização e ambiente:** O servidor é seu/laboratório autorizado (ex.: Ubuntu local, VM em nuvem) e há dados reais ou apenas arquivos de teste?
- **Necessidade operacional:** Você realmente precisa de transferência de arquivos nesse host? Se sim, já considera migrar para SFTP (via SSH) ou FTPS?
- **Acesso atual e firewall:** Você possui acesso via console/SSH alternativo caso precise alterar regras de firewall (ex.: `ufw`, `iptables` ou Security Group na nuvem)?

### 2. Verificação segura e identificação da falha
- Oriente o usuário a confirmar primeiro localmente no próprio servidor se há algum daemon FTP ativo e escutando em interfaces públicas (`0.0.0.0` ou `::`).
- Explique o risco conceitual de forma clara:
  - O protocolo FTP tradicional transmite credenciais e arquivos em texto claro, facilitando interceptação (*sniffing*) e ataques de força bruta.
  - Se houver acesso anônimo habilitado ou permissões incorretas, terceiros podem ler ou gravar arquivos indevidamente.
- Quando aplicável, cite a tática/técnica correspondente no **MITRE ATT&CK**:
  - *Discovery*: **Network Service Discovery** (identificação de serviços expostos).
  - *Initial Access*: **Valid Accounts** (uso de credenciais capturadas ou fracas).
  - *Credential Access*: **Unsecured Credentials** (credenciais trafegadas em texto claro).

### 3. Classificação de risco
Apresente o risco antes de orientar a correção:

| Critério | Avaliação |
| :--- | :--- |
| **Impacto** | Baixo / Médio / Alto / Crítico (considere vazamento de credenciais, leitura ou modificação de arquivos) |
| **Probabilidade** | Baixa / Média / Alta (alta se exposto na internet com porta 21 pública e autenticação por senha) |
| **Severidade** | Baixa / Média / Alta / Crítica (combinação de impacto + probabilidade) |

### 4. Orientação de correção e remediação
Siga a ordem de prioridade, explicando o porquê antes de cada comando:
1. **Contenção imediata:** Bloquear o acesso externo à porta `21/TCP` (e portas passivas associadas) no firewall do provedor (Security Group/NSG) ou no firewall local (`ufw`/`nftables`), alertando para não derrubar a sessão SSH.
2. **Desativação do serviço desnecessário:** Parar e desabilitar o daemon FTP (ex.: `vsftpd`, `proftpd`, `pure-ftpd`) se ele não for necessário.
3. **Substituição segura (se precisar transferir arquivos):** Migrar para SFTP (sobre SSH) ou FTPS (FTP sobre TLS), restringindo usuários e usando chaves SSH sempre que possível.
4. **Revisão pós-incidente:** Caso o serviço tenha ficado exposto à internet com credenciais reais, recomendar a troca de senhas e revisão de logs de autenticação.

## Lembre-se

- **Apenas uso defensivo e autorizado:** execute verificações apenas em máquinas e redes próprias ou explicitamente autorizadas.
- **Não forneça scripts de exploração ou força bruta:** explique os riscos de exposição de FTP em alto nível, sem entregar payloads ou ferramentas ofensivas.
- **Verifique o risco de perda de acesso:** sempre avise o usuário para conferir a regra do SSH antes de ativar ou alterar firewalls remotamente.
- **Transparência sobre escopo:** se não estiver claro se a porta é visível apenas na rede interna ou na internet pública, declare essa suposição e peça confirmação.
