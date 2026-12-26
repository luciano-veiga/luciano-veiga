<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
<img src="assets/header-dark.svg?v=2" alt="luciano-veiga" width="100%">
</picture>

[![Typing SVG](https://readme-typing-svg.demolab.com/?font=Fira+Code&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Network+%26+Infrastructure+Manager;ISP+%7C+Cloud+%7C+DevOps;AWS+Certified+Solutions+Architect;Construindo+solu%C3%A7%C3%B5es+em+SecDevOps)](https://git.io/typing-svg)

## Sobre Mim 👨‍💻

Trabalho com redes e infraestrutura em provedor de internet: BGP, OSPF, MikroTik, GPON e monitoramento com Zabbix e Grafana. Sou AWS Certified Solutions Architect e estudo para o CCNA.

Aqui eu mostro prática, não só certificado: laboratório de observabilidade validado, scripts RouterOS testados toda quarta e ferramentas que nasceram de problema real de operação. Se está neste perfil, foi testado antes de ser publicado.

🇧🇷 Português nativo · 🇺🇸 English: basic, improving

🌐 Portfólio: [lucianoveiga.is-a.dev](https://lucianoveiga.is-a.dev) · Redes inteligentes. Pessoas conectadas.

### 🌐 ISP & Redes
- 📡 Noc N2
- 🎧 Experiência em Gerenciamento de Equipes tecnica e administrativa
- 📶 Experiência prática com MikroTik (RouterOS, BGP, roteamento, QoS)
- 🏗️ Montagem e manutenção física de racks de datacenter (cabeamento, energia, climatização, organização de sala)

### 🏠 Homelab & Infraestrutura

- 🔧 Mantenho um homelab estruturado para testar e validar antes de levar pra produção
- 🐳 Orquestração de containers com Docker
- ☁️ Expandindo conhecimento em AWS (migração de workloads on-prem/homelab para nuvem)
- 🔄 Automatizando o que antes era manual de provisionamento a configuração

### 💻 Desenvolvimento

- 🛠️ Construo ferramentas para resolver problema de infra, não só configuro na mão
- 📊 Projeto atual: [homelab-monitoring](https://github.com/luciano-veiga/homelab-monitoring) laboratório de observabilidade estilo NOC/ISP via Docker Compose: Prometheus + Grafana + Node Exporter no host, MikroTik hEX S monitorado via SNMP (snmp_exporter) e Zabbix como segundo pilar com descoberta automática (LLD) de 75+ itens, com critérios de estabilidade (SLI/SLO) e runbooks reais de troubleshooting
- 📦 Também mantenho o [RouterForge NOC](https://github.com/luciano-veiga/mikrotik-failover-generator), gerador web de scripts `.rsc` para MikroTik com failover automático entre até 3 links WAN, 100% client-side (HTML/CSS/JS puro, sem backend)

## 🚀 Objetivos Atuais

- ☁️ Aprofundar AWS e arquiteturas híbridas (homelab + nuvem)
- 🐋 Evoluir para Kubernetes, saindo do Docker puro
- 📊 Implementar monitoramento de meu HomeLAB (Grafana + Prometheus) já uso essas ferramentas na operação do ISP
- 📝 Documentar mais o que já sei na prática de config de MikroTik a decisões de arquitetura de datacenter

## 🛠️ Tecnologias

- 🌐 **Redes:** MikroTik/RouterOS, BGP, montagem de datacenter
- ☁️ **Cloud:** AWS
- 🐳 **Infra:** Docker, IaC (em evolução)
- 💻 **Dev:** C#, ASP.NET Core, VueJS
- 🐧 **SO:** Linux

## 🎓 Formação


- 🎓 Análise e Desenvolvimento de Sistemas (ADS) — UniCesumar


## 📚 Estudo

💡 Atualmente estudo e desenvolvo projetos práticos envolvendo:

Cloud Computing (AWS)
Linux e Automação
Redes e Infraestrutura
Containers e Virtualização
DevOps e Observabilidade
Python e Automação com IA
Agentes de IA e Automação de Fluxos (n8n)

🎯 Meu objetivo é evoluir para desafios em Cloud, DevOps e SRE, unindo a experiência adquirida em infraestrutura tradicional às práticas modernas de engenharia de plataformas.

Aqui você encontrará laboratórios, estudos, projetos, automações e experimentos que fazem parte da minha evolução contínua.

📍 Sempre aberto a aprender, compartilhar conhecimento e construir conexões com profissionais de tecnologia.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucianoveiga-ti/) [![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:veiga.luciano@gmail.com) [![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5577981509804)

---

## 🚀 Projetos em Destaque

| Projeto | Problema | Solução | Stack Principal |
| --- | --- | --- | --- |
| 📊 **[homelab-monitoring](https://github.com/luciano-veiga/homelab-monitoring)** | Monitoramento caseiro isolado, sem visão de rede e sem redundância entre ferramentas | Laboratório estilo NOC/ISP via Docker Compose: Prometheus + Grafana + Node Exporter no host, MikroTik hEX S monitorado por SNMP (snmp_exporter), e Zabbix como segundo pilar com descoberta automática de 75+ itens, tudo com critérios de estabilidade (SLI/SLO) e runbooks reais de troubleshooting | Docker Compose, Prometheus, Grafana, Node Exporter, snmp_exporter, MikroTik/SNMP, Zabbix, PostgreSQL |
| 🔧 **[devops-home-lab](https://github.com/luciano-veiga/devops-home-lab)** | Lab DevOps completo exige múltiplos `docker run` manuais | Stack única via `docker compose up -d` com GitLab, Zabbix, Grafana, MiniStack (AWS local) | Docker Compose, GitLab, Zabbix, Grafana, Prometheus, MinIO, MiniStack |
| 🛡️ [devsecops-task-manager](https://github.com/luciano-veiga/devsecops-task-manager) | Pipelines CI/CD sem segurança nativa | Pipeline GitLab CI com SAST (Bandit), SCA (pip-audit), secrets (Gitleaks), DAST (OWASP ZAP) e gate SonarQube sobre app Flask | GitLab CI, Python/Flask, Bandit, Gitleaks, ZAP, SonarQube, Docker |
| 📡 [quarta-do-mikrotik](https://github.com/luciano-veiga/quarta-do-mikrotik) | Scripts MikroTik soltos, sem teste nem rollback, viram risco em produção | Série semanal: toda quarta um script RouterOS novo, testado em laboratório, documentado, com verificação e rollback | MikroTik, RouterOS, BGP, QoS, Automação de Redes |
| ☁️ **[aws-terraform-localstack-lab](https://github.com/luciano-veiga/aws-terraform-localstack-lab)** | Testar IaC na AWS real gera custo/risco | Módulos Terraform (VPC, EC2, S3, IAM) com Terratest + Checkov no CI, 100% LocalStack | Terraform, LocalStack, Terratest (Go), Checkov, GitHub Actions |
| 🎮 [plantao-noc](https://github.com/luciano-veiga/plantao-noc) | Analista NOC aprende a decidir só no plantão real, sob pressão | Jogo de treino jogável no navegador: o alarme toca, você decide e vê o runbook no final | HTML, CSS, JavaScript, GitHub Pages, Runbooks NOC/ISP |

---

## 📜 Certificações

**AWS**

- [AWS Certified Cloud Practitioner](https://www.credly.com/badges/0e405322-90f5-4801-b4dc-8f801d961ffb/public_url)
- [AWS Certified Solutions Architect – Associate](https://www.credly.com/badges/9777f540-902f-4aaf-97aa-985d760590b5/public_url)

**Google / Coursera**

- [Google IT Support Professional Certificate](https://www.credly.com/badges/5ca2644b-9beb-43b2-b668-0e4488cafbdf/public_url)
- [Google Data Analytics Professional Certificate](https://www.credly.com/badges/562e3b4b-0d52-49cb-be49-53a18f25c0c5/public_url)
- [Google Cybersecurity Professional Certificate (v.2)](https://www.credly.com/badges/9a0ea508-c87b-49cc-8876-f906bab91716/public_url)
- [Google AI Essentials](https://www.credly.com/badges/332bf185-6ce1-441f-be0b-aff044d89520/public_url)
- [Google Prompting Essentials](https://www.credly.com/badges/9b498d1a-4bfc-4682-9741-e604fe2ee83c/public_url)
- Cisco Networking Academy — Digital Safety and Security Awareness (dez/2026), Digital Awareness (dez/2026), Cisco Networking Academy Learn-A-Thon 2026 (dez/2026) — badges verificáveis em https://www.credly.com/users/luciano-veiga.0baad1ca/badges/credly

---



## 📊 Stats

[![Profile details](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=luciano-veiga&theme=github_dark)](https://github.com/luciano-veiga)

[![Repos per language](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=luciano-veiga&theme=github_dark)](https://github.com/luciano-veiga)
[![Most commit language](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=luciano-veiga&theme=github_dark)](https://github.com/luciano-veiga)

[![Streak](./profile/streak.svg)](https://github.com/luciano-veiga)



## 💻 Linguagens Mais Utilizadas

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=luciano-veiga&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)



![Profile Views](https://komarev.com/ghpvc/?username=luciano-veiga&color=0e75b6&style=flat-square)

---

### 🚀 Vamos transformar problemas de infraestrutura em soluções automatizadas

🔧 Explore e faça fork dos projetos · 🌟 deixe uma estrela · 🤝 ou me chama pra construirmos algo juntos.
