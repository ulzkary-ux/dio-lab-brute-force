# Auditoria de autenticação FTP

## Conceito
FTP é um protocolo de transferência de arquivos. Em sua forma tradicional, não protege adequadamente credenciais e conteúdo em trânsito. Uma conta com senha fraca pode permitir acesso não autorizado.

## Estudo com Medusa
Medusa é uma ferramenta modular que permite testar autenticação em serviços suportados. Em uma auditoria legítima, o escopo deve ser restrito a uma máquina própria, com autorização e uma lista pequena de senhas fictícias.

Exemplo de sintaxe para compreender os parâmetros (não executado):

```bash
medusa -h 192.168.56.102 -u usuario_de_teste -P wordlists/passwords.txt -M ftp
```

- `-h`: host de laboratório;
- `-u`: usuário de teste;
- `-P`: arquivo de senhas de laboratório;
- `-M ftp`: módulo FTP.

O IP e o usuário são ilustrativos. Antes de qualquer teste, confirme que o serviço FTP está ativo no alvo e que o uso foi autorizado. Não aumente a escala de tentativas nem use listas de senhas reais.

## O que observar em uma execução futura
- Se o serviço está ativo e acessível;
- Como o serviço responde a autenticações inválidas;
- Se há limitação de tentativas ou atrasos;
- Se os eventos são registrados em log.

Não registre nem publique senhas descobertas. Para o relatório, descreva o controle observado sem expor credenciais.
