# Recomendações de mitigação

| Risco | Controle recomendado |
|---|---|
| Senhas fracas | Política de senhas longas e únicas; bloquear senhas conhecidas como comprometidas |
| Reutilização de credenciais | MFA e gerenciador de senhas |
| FTP sem criptografia | Migrar para SFTP ou FTPS conforme necessidade |
| Tentativas repetidas | Rate limiting, atrasos progressivos e detecção de anomalias |
| Enumeração de usuários | Mensagens de erro genéricas e exposição mínima de informações |
| SMB exposto | Firewall, segmentação e desativação de versões/protocolos desnecessários |
| Falta de visibilidade | Logs centralizados, alertas e revisão periódica |

## Observação
Bloqueio de conta isoladamente pode ser abusado para causar indisponibilidade. Prefira controles em camadas, calibrados ao risco e acompanhados por monitoramento.
