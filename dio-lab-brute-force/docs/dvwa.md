# Estudo de autenticação web com DVWA

## Conceito
DVWA (Damn Vulnerable Web Application) é uma aplicação intencionalmente vulnerável, destinada a treinamento em segurança web. O formulário de login pode ser utilizado para estudar como aplicações lidam com tentativas repetidas de autenticação.

## Escopo
Instale o DVWA somente em uma VM de laboratório e mantenha-o acessível apenas pela rede Host-only. Use contas e senhas fictícias fornecidas para o próprio laboratório.

## Análise
Observe:
- Se há limite de tentativas;
- Se existe atraso progressivo ou bloqueio temporário;
- Se mensagens de erro revelam se o usuário existe;
- Se a aplicação registra falhas;
- Se a sessão é invalidada corretamente.

## Medusa e formulários web
A compatibilidade depende do módulo, método HTTP, parâmetros do formulário, cookies, tokens CSRF e versão da aplicação. Não existe um comando universal confiável para todo formulário DVWA. Antes de qualquer automação, leia a documentação da versão instalada e valide o comportamento manualmente, em escopo local e autorizado.

Este material não apresenta uma execução nem afirma que o login foi comprometido. O objetivo é documentar os controles que devem ser avaliados.
