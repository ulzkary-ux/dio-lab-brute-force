# Comandos de referência

> Exemplos para estudo. Não foram executados como parte deste projeto. Utilize-os somente em VMs próprias, isoladas e autorizadas.

## Informações de rede no Kali

```bash
ip addr
ip route
```

## Reconhecimento do alvo de laboratório

```bash
nmap -sV -oN reconhecimento.txt 192.168.56.102
```

Substitua o IP ilustrativo pelo endereço privado real do alvo. Restrinja a verificação à VM de laboratório.

## Consultar ajuda do Medusa

```bash
medusa -h
medusa -d
```

## Exemplo didático de sintaxe para FTP

```bash
medusa -h 192.168.56.102 -u usuario_de_teste -P wordlists/passwords.txt -M ftp
```

O exemplo não foi executado e não representa resultado validado. Use somente um usuário fictício e uma wordlist mínima criada para o laboratório. Não utilize credenciais reais ou listas vazadas.

## Sobre DVWA e SMB
A configuração dos módulos depende da versão do serviço e dos mecanismos de autenticação. Documente primeiro o formulário, os parâmetros e os controles disponíveis. Para SMB, avalie a configuração e os logs com contas fictícias; não realize password spraying em redes ou contas reais.
