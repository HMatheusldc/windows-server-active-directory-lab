# Módulo 1 — Requisitos e Instalação do Active Directory

## Ambiente do Laboratório
- **Hospedeiro:** Notebook Acer Nitro 5 (Windows 11)
- **Virtualização:** Oracle VM VirtualBox (`SRV-AD01-HM`)
- **Sistema Operativo:** Windows Server 2025 Standard Evaluation (Desktop Experience)
- **Rede:** Rede Interna

## 1.2 Configurações Iniciais do Servidor
- **1.2.1 Hostname:** Alterado para `professor` e reiniciado para aplicar a alteração.
- **1.2.2 Endereço IP:** IPv4 estático configurado com o DNS preferencial a apontar para o próprio servidor.(192.168.10.10/24, gateway 192.168.10.1 e DNS 192.168.10.10)
- **1.2.3 Acesso Remoto:** Área de Trabalho Remota (RDP) ativada nas propriedades do sistema.
- **1.2.4 Windows Defender:** Verificação da proteção contra ameaças e firewall ativa.

## 1.3 Requisitos e Promoção do AD DS
- **Requisitos técnicos:** Pelo menos 250 MB de espaço livre em disco (200 MB para base de dados + 50 MB para logs), sistema de ficheiros NTFS (para o `SYSVOL`) e serviço DNS.
- **Promoção:** Instalação da função *Active Directory Domain Services (AD DS)*, criação de nova floresta/domínio (`ifrs.local`) com DNS e definição de palavra-passe DSRM complexa (Usado a senha DSRM@2026).

## 1.4 Validação Final
- Confirmação do reinício automático e autenticação no domínio após a promoção a Controlador de Domínio.

## Capturas de Ecrã do Módulo
- `prints/01-hostname.png` — Nome do computador atualizado (`professor`)
- `prints/02-ip-fixo.png` — Configuração IPv4 estática e DNS local
- `prints/03-acesso-remoto.png` — Acesso remoto (RDP) habilitado
- `prints/04-windows-defender.png` — Estado do Windows Defender
- `prints/05-promocao-adds.png` — Revisão das opções antes da promoção do AD DS
- `prints/06-ad-finalizado.png` — Ecrã de início de sessão / Server Manager após promover o domínio
