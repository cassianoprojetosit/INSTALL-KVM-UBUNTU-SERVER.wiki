# 🖥️ Tutorial: Criação de Template VM Ubuntu 24.04 no KVM (Libvirt)

<div align="center"> 
    <img src="https://img.shields.io/badge/KVM-Template-red?style=for-the-badge&logo=linux" alt="KVM Template"> 
    <img src="https://img.shields.io/badge/Ubuntu_Server-24.04_LTS-orange?style=for-the-badge&logo=ubuntu" alt="Ubuntu 24.04"> 
    <img src="https://img.shields.io/badge/Netplan-Dynamic_IP-blue?style=for-the-badge" alt="Netplan"> 
    <img src="https://img.shields.io/badge/Status-Validated-success?style=for-the-badge" alt="Status"> 
</div>

---

### 📝 Descrição
Este guia técnico descreve o processo passo a passo para preparar uma Máquina Virtual (VM) **Ubuntu 24.04** no ambiente **KVM/Libvirt**, transformando-a em um **Template Reutilizável**. O foco principal é garantir que clones futuros não sofram com conflitos de rede, duplicação de IDs ou problemas de endereçamento MAC.

---

## 📋 Índice
1. [📌 Cenário Base](#-cenário)
2. [⚠️ O Desafio: Problema de Rede](#️-problema-encontrado-durante-o-processo)
3. [🔎 Causa Raiz](#-causa)
4. [✅ Solução Implementada](#-solução-implementada)
5. [🚀 Passo a Passo: Criação do Template](#-passo-a-passo--criando-o-template-correto)
6. [📦 Processo de Clonagem](#-clonando-a-vm)
7. [🧠 Boas Práticas](#-boas-práticas-para-templates-kvm)
8. [🎯 Resultado Final](#-resultado-final)

---

## 📌 Cenário
Para este guia, consideramos o seguinte ambiente de virtualização:

| Atributo | Detalhe |
| :--- | :--- |
| **Hypervisor** | KVM + Libvirt |
| **Rede Padrão** | 192.168.122.0/24 (NAT) |
| **VM Base** | `vm-base-template` |
| **Interface** | `enp1s0` |

---

## ⚠️ Problema Comum na Clonagem
Ao realizar uma clonagem direta sem preparação, é comum encontrar os seguintes sintomas na VM clonada:
- Interface de rede em estado **DOWN**.
- Ausência de IP via DHCP.
- Falha total de conectividade (ping).
- `virsh domifaddr` retornando vazio.

### 🔎 A Causa
O arquivo `/etc/netplan/50-cloud-init.yaml` geralmente contém um vínculo explícito ao endereço MAC original:
```yaml
match:
  macaddress: "MAC_ANTIGO"
```
Como o clone recebe um novo endereço MAC, o Netplan falha ao aplicar a configuração, resultando em uma interface inativa.

---

## ✅ Solução Implementada
A estratégia consiste em remover o vínculo rígido com o hardware (MAC address) e simplificar a configuração de rede para que seja agnóstica ao clone.

### 🚀 PASSO A PASSO — Preparação do Template

#### 1️⃣ Configuração Dinâmica de Rede
Edite o arquivo Netplan (`sudo nano /etc/netplan/50-cloud-init.yaml`) e utilize uma configuração genérica:
```yaml
network:
  version: 2
  ethernets:
    enp1s0:
      dhcp4: true
```
> **Nota:** Remova completamente as seções `match`, `macaddress` e `set-name`.

#### 2️⃣ Aplicar e Validar
```bash
sudo netplan generate
sudo netplan apply
# Verifique se o IP foi recebido corretamente
ip a
```

#### 3️⃣ Limpeza de Identidade (Sanitização)
Antes de desligar a VM para torná-la um template, execute os comandos de limpeza:

| Ação | Comando | Objetivo |
| :--- | :--- | :--- |
| **Machine ID** | `sudo truncate -s 0 /etc/machine-id` | Evita duplicação de IDs em logs e rede. |
| **SSH Keys** | `sudo rm /etc/ssh/ssh_host_*` | Força o clone a gerar novas chaves no boot. |
| **Cloud-Init** | `sudo apt purge cloud-init -y` | (Opcional) Remove conflitos se não for usar automação. |

#### 4️⃣ Finalização
```bash
sudo poweroff
```

---

## 📦 Clonando a VM
Com o template desligado e limpo, utilize o comando `virt-clone` no host:

```bash
virt-clone \
  --original vm-base-template \
  --name nova-vm \
  --auto-clone
```

**Este processo garante:**
- Geração automática de novo disco e MAC address.
- Rede funcional no primeiro boot.
- Identidade única para a nova instância.

---

## 🧠 Boas Práticas para Templates KVM
- **DHCP:** Sempre utilize DHCP no template para evitar conflitos de IP estático.
- **Hardware Agnostic:** Nunca fixe endereços MAC ou nomes de interface específicos de hardware.
- **Limpeza:** Sempre limpe o `machine-id` e as chaves SSH do host.
- **Minimalismo:** Remova pacotes desnecessários e logs antigos para manter o disco do template pequeno.

---

## 🎯 Resultado Final
Seguindo este fluxo, você terá um ambiente de virtualização ágil e profissional, onde:
✔ Clones recebem conectividade imediata.
✔ Não existem conflitos de identidade na rede.
✔ O provisionamento de novas máquinas é reduzido a segundos.

---
> **Documento:** README_KVM_Template.md  
> **Versão:** 1.0.0  
> **Última atualização:** 13 de Fevereiro de 2026
