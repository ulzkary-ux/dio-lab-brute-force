# Estudo de enumeração e password spraying em SMB

## Conceitos
SMB é utilizado para compartilhamento de arquivos e recursos em redes. A enumeração de usuários procura identificar contas existentes. Password spraying é uma técnica que testa uma ou poucas senhas comuns contra várias contas, tentando reduzir a chance de bloqueio por conta.

## Riscos
- Exposição de nomes de usuários;
- Senhas fracas ou reutilizadas;
- Acesso indevido a compartilhamentos;
- Falta de monitoramento de falhas distribuídas entre várias contas.

## Abordagem segura
Em um laboratório próprio, utilize apenas contas fictícias criadas para o exercício. Confirme previamente o escopo e as regras de bloqueio. Evite executar tentativas automatizadas em contas reais ou em ambientes corporativos.

A enumeração pode ser estudada inicialmente por meio da configuração do serviço e dos registros administrativos, sem coletar usuários de terceiros. Para o relatório, registre se a enumeração é possível, quais controles restringem o acesso e quais eventos são auditados.

## Medidas de mitigação
- Desabilitar SMBv1 quando não for necessário;
- Restringir SMB por firewall e segmentação;
- Exigir senhas fortes e MFA nos acessos compatíveis;
- Remover contas inativas e revisar privilégios;
- Monitorar falhas distribuídas e padrões de password spraying;
- Aplicar políticas de bloqueio/limitação equilibradas para evitar negação de serviço.
