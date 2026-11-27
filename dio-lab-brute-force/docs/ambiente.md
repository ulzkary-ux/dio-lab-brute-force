# Preparação do ambiente

## Objetivo
Planejar um laboratório local com duas máquinas virtuais e, se necessário, uma terceira VM para o DVWA.

## Requisitos sugeridos
- VirtualBox instalado em computador compatível com virtualização por hardware.
- Kali Linux em imagem oficial para VirtualBox.
- Metasploitable 2 obtido de fonte confiável.
- Espaço em disco e memória suficientes para executar as VMs sem comprometer o sistema hospedeiro.

A alocação de RAM e CPU deve considerar a capacidade real do computador. Não há uma configuração universal.

## Rede isolada
1. No VirtualBox, crie uma rede Host-only.
2. Conecte as interfaces de rede das VMs a essa rede.
3. Não configure redirecionamento de portas do roteador para essas máquinas.
4. Confirme que as VMs conseguem se comunicar apenas dentro do laboratório.
5. Registre os endereços IP atribuídos.

**Atenção:** máquinas vulneráveis não devem ser expostas à internet nem conectadas a redes corporativas ou domésticas compartilhadas.

## Reconhecimento inicial
No Kali, consulte a configuração local:

```bash
ip addr
ip route
```

Depois de confirmar o IP e a faixa da rede isolada, faça descoberta de serviços somente no endereço da VM de laboratório:

```bash
nmap -sV -oN reconhecimento.txt 192.168.56.102
```

O endereço acima é ilustrativo. Substitua-o pelo IP efetivamente atribuído ao alvo. Não faça varreduras em redes de terceiros.

## Registro
Anote versão das VMs, configuração de rede, IPs privados e serviços identificados. Não inclua credenciais reais no repositório.
