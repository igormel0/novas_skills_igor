# Skill: FTP Exposure Detection (`ftp-exposure-detection`)

Esta skill orienta o agente na detecção, avaliação de risco e remediação defensiva de portas FTP expostas erroneamente (como `21/TCP`, `20/TCP` e portas de modo passivo) em servidores próprios ou ambientes de laboratório.

## O que ela faz

Em vez de apenas despejar comandos de firewall, a skill conduz o usuário em um fluxo estruturado de segurança:

1. **Triagem:** confirma autorização, necessidade real de FTP e se há acesso seguro para alterações.
2. **Diagnóstico:** ajuda a checar localmente se o serviço está exposto e explica os riscos do FTP em texto claro (incluindo mapeamento no MITRE ATT&CK).
3. **Classificação:** avalia impacto, probabilidade e severidade.
4. **Remediação:** orienta a contenção no firewall, desativação do serviço desnecessário ou migração para alternativas seguras (SFTP/FTPS).

## Exemplos de uso

- Verificar se um servidor Ubuntu de laboratório deixou a porta `21` aberta por engano.
- Responder a um alerta de segurança indicando exposição de FTP em uma VM na nuvem.
- Planejar a substituição segura de FTP tradicional por SFTP.
