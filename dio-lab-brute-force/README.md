# Laboratório de Auditoria de Senhas: Kali Linux, Medusa e Análise de Vulnerabilidades

> **Natureza deste material:** projeto de estudo e planejamento de laboratório. Os procedimentos abaixo são exemplos destinados exclusivamente a um ambiente próprio, isolado e autorizado. **Nenhum ataque ou teste foi executado para produzir esta documentação.** Não interprete exemplos, endereços ou resultados esperados como evidências reais.

## 1. Objetivo

Estudar como tentativas automatizadas de autenticação podem expor senhas fracas em serviços FTP, SMB e aplicações web, além de identificar medidas de prevenção e monitoramento.

## 2. Escopo e segurança

O laboratório proposto utiliza:
- **Kali Linux:** estação de auditoria, com ferramentas como Nmap e Medusa.
- **Metasploitable 2:** máquina intencionalmente vulnerável para exercícios locais.
- **DVWA:** aplicação web deliberadamente vulnerável, instalada em ambiente de laboratório.

A rede deve ser **Host-only**, sem encaminhamento de portas para a internet. Utilize somente contas e sistemas de sua propriedade ou para os quais tenha autorização explícita. Não reutilize senhas reais nem wordlists obtidas de vazamentos.

## 3. Arquitetura proposta

| Componente | Função |
|---|---|
| Kali Linux | Reconhecimento e auditoria controlada |
| Metasploitable 2 | Alvo de laboratório para FTP/SMB |
| DVWA | Aplicação para estudar autenticação web |
| VirtualBox Host-only | Comunicação isolada entre VMs |

Endereços IP como `192.168.56.101` e `192.168.56.102` são **exemplos**. Os endereços reais devem ser descobertos no próprio laboratório.

## 4. Metodologia de estudo

1. Preparar as máquinas virtuais e uma rede isolada.
2. Identificar os endereços IP atribuídos às VMs.
3. Reconhecer os serviços disponibilizados pelo alvo.
4. Estudar a auditoria de autenticação FTP com Medusa.
5. Analisar os riscos de tentativas automatizadas em formulários web DVWA.
6. Estudar enumeração de usuários e password spraying em SMB.
7. Registrar observações, limitações e recomendações de mitigação.

Consulte `docs/ambiente.md`, `docs/ftp.md`, `docs/dvwa.md` e `docs/smb.md` para o detalhamento.

## 5. Ferramentas estudadas

- **Kali Linux:** distribuição voltada a testes de segurança.
- **Nmap:** descoberta de hosts e serviços.
- **Medusa:** ferramenta modular de auditoria de autenticação.
- **DVWA:** aplicação web intencionalmente vulnerável.
- **VirtualBox:** virtualização do ambiente.

## 6. Resultados e evidências

Como o laboratório não foi executado, este repositório não apresenta resultados empíricos, capturas de tela ou credenciais validadas. Os exemplos são referências para uma futura execução. Após realizar os testes, substitua esta seção por evidências próprias, removendo ou ocultando credenciais, tokens, endereços públicos e quaisquer dados sensíveis.

Sugestão de evidências:
- Configuração Host-only das VMs;
- IPs identificados dentro do laboratório;
- Resultado de reconhecimento do Nmap;
- Saída do teste autorizado, com senhas ocultadas;
- Configuração de proteção aplicada e sua validação.

## 7. Principais recomendações de mitigação

- Exigir senhas longas, únicas e não reutilizadas.
- Preferir SSH/SFTP a FTP sem criptografia.
- Desabilitar serviços e contas desnecessários.
- Aplicar MFA sempre que disponível.
- Implementar limitação de tentativas, atrasos progressivos e bloqueios proporcionais.
- Monitorar falhas de autenticação e alertar sobre padrões anormais.
- Evitar bloqueios que permitam negação de serviço por terceiros.
- Restringir SMB a redes e hosts que realmente necessitem do serviço.
- Manter sistemas atualizados e revisar permissões.
- Em aplicações web, utilizar proteção contra automação, controles de sessão e mensagens de erro que não revelem se o usuário existe.

## 8. Conclusão

O estudo mostra que a segurança de autenticação depende de controles em camadas: senhas robustas, autenticação multifator, limitação de tentativas, segmentação de rede e monitoramento. Ferramentas como Nmap e Medusa podem apoiar auditorias autorizadas, mas seus resultados precisam ser interpretados no contexto e documentados com transparência.

## 9. Referências

- Kali Linux: https://www.kali.org/
- Medusa: http://www.foofus.net/jmk/medusa/medusa.html
- DVWA: https://github.com/digininja/DVWA
- Nmap Reference Guide: https://nmap.org/book/man.html
- Oracle VirtualBox: https://www.virtualbox.org/manual/
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

---
**Autoria:** [adicione seu nome]  
**Trilha:** Segurança da Informação — DIO  
**Status:** documentação de estudo; laboratório ainda não executado.
