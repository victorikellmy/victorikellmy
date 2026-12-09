# Olá 👋, eu sou o Victor Rikellmy

### Analista de Sistemas · Desenvolvedor Full Stack (Java/Spring + React) · Agentes de automação · Infraestrutura

🎓 Graduado em **Sistemas para Internet** (IFTO) · Pós-graduando em **Ciência de Dados**
🤖 Certificado em **Construção e Deploy de Agentes de IA**, Data Science Academy (96 h, 100% de aproveitamento) · [credencial](https://mycourse.app/XcCIQIYcvCo3X5sxY)
📍 Palmas, Tocantins · 💼 [LinkedIn](https://www.linkedin.com/in/victor-rikellmy-94980a1a8)

---

## 🚀 Sobre mim

Sou Analista de Sistemas na **Fundação Pró-Tocantins (FPTO)**. Lá eu desenho e desenvolvo, sozinho e de ponta a ponta, um **ecossistema de mais de 15 sistemas**: web, apps Android, agentes de automação e a infraestrutura que roda tudo isso. Vários deles nasceram como reconstrução de sistemas PHP antigos, trazendo junto a migração de dados e de senhas.

- ☕ **Back-end:** Java 21 a 26, Spring Boot 3 e 4, Spring Security, Spring Modulith, JPA, Flyway, PostgreSQL e Oracle
- ⚛️ **Front-end:** React 19 + TypeScript + Vite, Thymeleaf e um design system próprio com tema claro e escuro
- 📱 **Mobile:** Android com Kotlin e Jetpack Compose, modo offline, leitor de código de barras e biometria
- 🤖 **Automação:** agentes em Python com Playwright que conciliam e lançam pagamentos num ERP web, com aprovação humana; chatbot de WhatsApp
- 🔐 **Infra e segurança:** Linux, Docker, Active Directory (Samba AD/DC e Windows Server), LDAP/LDAPS, monitoramento e LGPD
- 🚀 Cofundador da **Noova System**, empresa de software de gestão empresarial

> Os sistemas da Fundação têm código privado. Cada link abre uma **vitrine** com funcionalidades, arquitetura e decisões técnicas. Faço demonstrações mediante solicitação.

---

## 🤖 Agentes e automação

| Projeto | O que faz | Stack |
|---|---|---|
| **[Agente de comprovantes](https://github.com/victorikellmy/agentes-financeiros-fpto)** | Lê os comprovantes de pagamento do dia (PDFs do banco), separa um PDF por comprovante e concilia cada um com o lançamento de Contas a Pagar no ERP web. O casamento segue regras explícitas: código de barras, valor + CNPJ/CPF ou chave Pix, e valor + conta + data. Também detecta duplicidade, pagamento em partes e lançamentos ambíguos. Tudo o que é incerto vai para a confirmação de um responsável, e nenhum dado financeiro fica no repositório. | `Python` `Playwright` `pdftotext` `SQLite` |
| **[Agente de solicitações de pagamento](https://github.com/victorikellmy/agentes-financeiros-fpto)** | Lê os PDFs de compras, monta a solicitação de pagamento, cadastra o fornecedor que falta e lança no ERP só o que foi liberado. Tem um painel no sistema de Almoxarifado com fila de execuções, histórico de quem pediu e botão "liberar e lançar" com confirmação. | `Python` `Playwright` `Spring Boot` |
| **[Agentes do plano de saúde](https://github.com/victorikellmy/fa-saude-gestao)** | Cadeia mensal de agentes (dependentes, faixa etária e consignação) com **revisão por IA (Claude)**. A regra é aplicada pelo código, a IA só pode barrar casos estranhos, e nenhum nome ou CPF sai do servidor. | `Java` `Spring Boot` `Anthropic SDK` |
| **[Agentes de infraestrutura](https://github.com/victorikellmy/infra-monitor-fpto)** | Agentes com **Spring AI + Claude** que usam os serviços do monitor como ferramentas, com guardrails em camadas e aprovação humana registrada. | `Spring AI` `Claude` |
| **[Chatbot de WhatsApp](https://github.com/victorikellmy/chatbot-whatsapp-triagem)** | Faz a triagem do atendimento pela API oficial da Meta: menu interativo, encaminhamento por setor e transferência para um atendente humano, com o bot voltando a responder sozinho depois de um tempo. | `Node.js` `Express` `WhatsApp Cloud API` `SQLite` |

---

## 🏢 Ecossistema de gestão da FPTO

| Sistema | O que faz | Stack |
|---|---|---|
| ⭐ **[Gestão Patrimonial e Frota](https://github.com/victorikellmy/sistema-patrimonial-fpto)** | Cerca de 2 mil bens patrimoniais, levantamentos em campo, frota (abastecimentos, cautelas, seguros e sinistros), diárias, relatórios em PDF e Excel, auditoria e 50 testes automatizados | `Java 21` `Spring Boot 3` `React 19` `TypeScript` `PostgreSQL` `Docker` |
| **[Almoxarifado](https://github.com/victorikellmy/sistema-almoxarifado-fpto)** | Materiais, compras, entradas e saídas por bipagem, setores, importação de catálogo, integração com o Patrimônio, login pelo Active Directory (LDAPS) e API REST para o app | `Java 26` `Spring Boot 4` `Spring Modulith` `Thymeleaf` `PostgreSQL` |
| **[Financeiro](https://github.com/victorikellmy/sistema-financeiro-fpto)** | Solicitações de pagamento, fila financeira, fluxo de caixa, orçamento, plano de contas, centros de custo, prestação de contas, contabilidade, fornecedores e comprovantes | `Java 25` `Spring Boot 4` `Spring Modulith` `Flyway` `PostgreSQL` |
| **[Recursos Humanos](https://github.com/victorikellmy/sistema-rh-fpto)** | Colaboradores, folha, férias, ponto e frequência, afastamentos, benefícios, avaliações de desempenho, pesquisa de clima, recrutamento, onboarding, treinamentos, indicadores e portal do colaborador, com dados migrados de uma plataforma de RH externa | `Java 21` `Spring Boot 3` `Thymeleaf` `PostgreSQL` |
| **[Pecúlio Militar](https://github.com/victorikellmy/sistema-peculio-militar-fpto)** | Processos de pecúlio, cadastro de militares, adiantamentos e ofícios, com **identificação por impressão digital** (SourceAFIS) e assinatura digital de documentos | `Java 26` `Spring Boot 4` `SourceAFIS` `PDFBox` |
| **[Plano de saúde (Protocantins)](https://github.com/victorikellmy/plano-saude-protocantins)** | Reconstrução do sistema PHP antigo: titulares, dependentes, mensalidades, atendimentos, estatísticas, comunicados e um portal de autoatendimento para o titular, com trilha de auditoria e login por LDAP | `Java 21` `Spring Boot 3` `Thymeleaf` `PostgreSQL` `LDAP` |
| **[Transportes](https://github.com/victorikellmy/sistema-transportes-fpto)** | Reconstrução do sistema PHP: frota, deslocamentos, manutenções, cautelas com termo em PDF e fluxo de diárias (solicitada → confirmada → deferida → paga). As senhas MD5 antigas viram BCrypt no primeiro acesso | `Java 21` `Spring Boot 3` `Thymeleaf` `Flyway` |
| **[FA-Saúde](https://github.com/victorikellmy/fa-saude-gestao)** | Portal do plano de saúde: auditoria, glosas, faturamento, coparticipação, consignação, carteirinha, reembolso e chamados, com leitura somente leitura da base do plano e agentes de IA | `Java 25` `Spring Boot` `Oracle` `PostgreSQL` `Claude` |
| **[Jurídico](https://github.com/victorikellmy/sistema-juridico-fpto)** *(em desenvolvimento)* | Processos, agenda, conselho, documentos e pessoas | `Java 21` `Spring Boot 4` `Thymeleaf` |
| **[Clínicas](https://github.com/victorikellmy/sistema-clinicas)** *(em desenvolvimento)* | Gestão de clínicas multidisciplinares: pacientes, agendamento, convênios, guias de autorização, procedimentos TUSS e tabela de preços | `Java 21` `Spring Boot 3` `Flyway` `PostgreSQL` |

### 🧩 Plataforma e infraestrutura

| Projeto | O que faz | Stack |
|---|---|---|
| **[fpto-commons](https://github.com/victorikellmy/biblioteca-fpto-commons)** | Biblioteca compartilhada pelos serviços: erros padronizados (RFC 7807), paginação, ID de correlação entre serviços e envelope de eventos para RabbitMQ, com versionamento semântico dos contratos | `Java 25` `Spring Boot 4` |
| **[Infra Monitor](https://github.com/victorikellmy/infra-monitor-fpto)** | Painel em tempo real dos servidores: containers Docker, CPU, RAM e rede, discos, backups, atualizações pendentes, Active Directory/DNS e alertas. Coleta por SSH e PowerShell e envia as atualizações por WebSocket | `Java 25` `Spring Boot 4` `React 19` `Tailwind` `WebSocket` `Docker` |

### 📱 Apps Android

| App | O que faz | Stack |
|---|---|---|
| **Patrimônio** | Levantamento patrimonial em campo com checklist, foto, leitura de código de barras e QR, **modo offline** com fila de envio, frota e diárias por perfil, e credenciais guardadas de forma criptografada | `Kotlin` `Jetpack Compose` `Retrofit` |
| **Almoxarifado** | Saída de materiais por bipagem e acompanhamento do almoxarifado, com desbloqueio por biometria | `Android` `Biometric API` |

---

## 🛠️ Tecnologias e ferramentas

<div align="center">
  <img align="center" alt="Java" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg">
  <img align="center" alt="Spring Boot" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/spring/spring-original.svg">
  <img align="center" alt="Python" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg">
  <img align="center" alt="TypeScript" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg">
  <img align="center" alt="React" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg">
  <img align="center" alt="Kotlin" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/kotlin/kotlin-original.svg">
  <img align="center" alt="Node.js" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg">
  <img align="center" alt="PostgreSQL" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg">
  <img align="center" alt="Oracle" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/oracle/oracle-original.svg">
  <img align="center" alt="Docker" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg">
  <img align="center" alt="Linux" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg">
  <img align="center" alt="Android" height="40" width="45" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/android/android-original.svg">
</div>

---

## 📊 Atividade

<div align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=victorikellmy&show_icons=true&locale=pt-br&hide_border=true&count_private=true">
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=victorikellmy&layout=compact&locale=pt-br&hide_border=true">
</div>

---

<div align="center">
  <img src="https://cdn.dribbble.com/users/239755/screenshots/4557515/01-boba-fett_sticker_davegamez.gif" width="200" alt="Boba Fett GIF">
</div>
