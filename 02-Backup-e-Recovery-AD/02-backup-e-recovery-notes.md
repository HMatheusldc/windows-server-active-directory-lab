# Módulo 02 — Backup e Recovery do Active Directory

Documentação prática da preparação de armazenamento dedicado, instalação do serviço de backup, execução da cópia do **System State** e procedimento de restauração em **Modo de Restauração dos Serviços de Diretório (DSRM)** no servidor `SRV-AD01-HM` (`professor` / `ifrs.local`).

---

## 1. Conceitos e Tipos de Backup no Windows Server
* O recurso **Windows Server Backup** não vem instalado por padrão e deve ser adicionado via **Server Manager**.
* O backup não pode ser gravado na própria partição do sistema operacional (`C:\`), exigindo uma unidade/disco dedicado (neste laboratório, **`E:`**) ou um compartilhamento de rede (`\\servidor\compartilhamento`).
* **Tipos de backup suportados:**
  * **Backup Completo:** Copia todo o sistema, programas e dados do sistema de arquivos, alterando o atributo de arquivamento de cada arquivo.
  * **Backup Incremental:** Copia apenas arquivos novos ou modificados desde o último backup que possuam o atributo de arquivamento.
  * **Backup Personalizado:** Permite selecionar volumes, pastas específicas ou apenas o **Estado do Sistema (*System State*)**.

---

## 2. Preparação do Disco Dedicado (`E:`)
1. Com a VM `SRV-AD01-HM` desligada no **Oracle VM VirtualBox**, foi adicionado um segundo disco virtual (`.vdi` de 20 GB) à controladora SATA.

![Disco Virtual Adicionado no VirtualBox](./prints/01-disco-virtualbox.png)

2. Após inicializar a VM, o novo disco foi inicializado pelo **Gerenciamento de Disco** (`diskmgmt.msc`) e formatado em **NTFS** com a letra **`E:`** (utilizada como alternativa à letra `D:`).

![Partição E Formatada em NTFS](./prints/02-particao-e.png)

---

## 3. Instalação do Windows Server Backup
1. No **Server Manager**, acessei **Manage → Add Roles and Features**.
2. Avancei até a etapa **Features** e marquei **Windows Server Backup**, concluindo a instalação do recurso.

![Instalação do Windows Server Backup](./prints/03-instalacao-backup.png)

---

## 4. Execução do Backup do Active Directory (*System State*)
1. Em **Tools → Windows Server Backup → Local Backup**, iniciei o assistente **Backup Once...** com a opção **Different options → Custom**.
2. Selecionei o item **System State** (Estado do Sistema) e defini como destino o volume local **`E:`**.
3. O backup gerou a pasta `WindowsImageBackup` em `E:\` (~8 GB / 10.000+ arquivos no Windows Server 2025) e foi concluído com status **Completed**.

![Backup do System State Concluído](./prints/04-backup-concluido.png)

---

## 5. Restauração do Active Directory em Modo DSRM
1. Antes de alterar o modo de inicialização, foi criado um **Snapshot** da VM no VirtualBox por segurança.
2. Configurei a inicialização em modo de reparo do AD pelo `msconfig` (aba **Boot → Safe boot → Active Directory repair**, equivalente ao comando `bcdedit /set safeboot dsrepair`) e reiniciei o servidor.
3. No modo **DSRM**, realizei login local como `.\Administrator` utilizando a senha DSRM definida na promoção do domínio.
4. No **Windows Server Backup**, executei **Recover... → This server**, selecionei a data do backup armazenado na unidade **`E:`** e restaurei o **System State**.

![Restauração do System State no Modo DSRM](./prints/05-restauracao-ad.png)
