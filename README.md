# 🔐 Laboratório de Força Bruta com Medusa e Kali Linux

![Ambiente DVWA e Hydra](images/06-hydra-dvwa-ambiente.png)

## 📌 Objetivo
Implementar, documentar e compartilhar um projeto prático de auditoria de segurança utilizando **Kali Linux** e a ferramenta **Medusa**, em conjunto com ambientes vulneráveis (**Metasploitable 2** e **DVWA**), simulando ataques de força bruta em FTP, SMB e formulário web, além de discutir medidas de mitigação.

⚠️ **Aviso:** Todos os testes foram realizados em ambiente controlado e isolado (rede Host-Only no VirtualBox), sem qualquer exposição à internet ou a sistemas de terceiros. O conhecimento aqui documentado tem fins exclusivamente educacionais e de defesa.

---

## 🖥️ Ambiente do Laboratório

- **Sistema Hospedeiro:** Windows 11 (notebook HP)
- **Virtualizador:** Oracle VirtualBox
- **Máquina Atacante:** Kali Linux (`192.168.56.102`)
- **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`)
- **Aplicação Web Vulnerável:** DVWA (rodando localmente no Kali em `http://127.0.0.1:42001`)
- **Rede:** Placa de Rede Exclusiva de Hospedeiro (Host-Only), garantindo isolamento total

### Dificuldades encontradas na configuração do ambiente
Durante a configuração inicial, o **Metasploitable 2** travava na tela `Starting up...`. A causa raiz era o conflito entre o **Hyper-V / Hipervisor do Windows 11** e o VirtualBox. As seguintes soluções foram aplicadas em conjunto:

1. Desativação do Hipervisor do Windows via Prompt de Comando:
   ```cmd
   bcdedit /set hypervisorlaunchtype off