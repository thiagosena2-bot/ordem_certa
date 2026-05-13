#- Bem vindo ao Ordem Certa SaaS - Gestão de Serviços de Alta Performance

Bem-vindo ao repositório do **Ordem Certa**, um software B2B (SaaS) projetado para revolucionar a gestão de oficinas mecânicas, assistências técnicas e centros de estética automotiva. 

O foco deste projeto é **Fricção Zero**. Ao contrário de ERPs tradicionais e burocráticos, o Ordem Certa é construído sob a premissa de que a operação no "chão de fábrica" (técnicos com a mão suja) e no balcão de atendimento (fila de clientes) não pode parar para preencher formulários longos.

---

#- Visão Geral do Produto

O sistema é dividido em três perfis de acesso sob uma arquitetura de **Role-Based UI (Interface Baseada em Papéis)**, garantindo que cada funcionário veja apenas o que importa para a sua função.

1. **O Dono (Visão Estratégica/Tribunal):** Focado em métricas financeiras, auditoria de exceções e configurações de catálogo.
2. **A Recepção (Visão de Funil):** Focada em criar Fichas de Atendimento rapidamente (mesmo sem os dados completos do cliente na hora) e realizar cobranças.
3. **O Técnico (Visão de Linha de Produção):** Uma interface em Kanban otimizada para tablets ou celulares via Kiosk Mode (Modo Terminal), onde ele apenas puxa Ordens de Serviço (OS), pausa e finaliza, sem distrações.

---

#- Principais Funcionalidades e Regras de Negócio

## 1. Onboarding Fricção Zero
* Cadastro inicial. O Administrador escolhe seu nicho de atuação e o sistema auto-popula um catálogo de serviços base. 
* Primeira OS criada em modo de tutorial, validando o valor do software antes de exigir dados fiscais ou pagamentos.

## 2. Separação Ficha vs. Ordem de Serviço (OS)
* **Ficha de Atendimento:** A pasta raiz do cliente (ex: "Honda Civic do Carlos").
* **OS:** As tarefas desmembradas (ex: "Troca de Óleo", "Alinhamento"). Vários técnicos podem puxar OSs da mesma ficha simultaneamente sem conflito.

## 3. Acesso de Funcionários (BYOD e Kiosk Mode)
* Funcionários não criam contas. Eles acessam através do link mágico do subdomínio da empresa (`app.ordemcerta.com/loja/nome`) usando o **Workspace ID + PIN de 4 dígitos**.
* Sistema antissabotagem: Permite travar um tablet na loja apenas na tela de login de funcionários.

## 4. Cronômetro Inteligente
* O tempo de execução de cada OS é medido automaticamente.
* Se um técnico arrastar a OS para a coluna "Aguardando Peça", o cronômetro é congelado no back-end, garantindo que o tempo de espera de fornecedores não prejudique a métrica de produtividade do funcionário.

## 5. Auditoria de Exceções (A Flag Amarela ⚠️)
* Técnicos ou atendentes não são travados se precisarem dar um desconto ou adicionar uma peça extra.
* No entanto, qualquer desvio de valor do catálogo aciona uma **Flag Amarela**. A OS finalizada não vai apenas para o histórico, ela cai na "Caixa de Entrada de Auditoria" do Administrador, onde ele deve explicitamente Aprovar ou Contestar a ação.

---

#- Arquitetura do Banco de Dados (Core)

A base do sistema funciona sob uma estrutura Multi-Tenant (múltiplas empresas no mesmo banco), baseada nas seguintes tabelas principais:

1. `empresas`: O Tenant (Dono do negócio).
2. `usuarios`: A equipe, com controle de cargo e PIN de acesso.
3. `catalogo_servicos`: Os serviços predefinidos e precificados pelo sistema e pelo ADM.
4. `fichas_atendimento`: A entidade agrupadora criada pela recepção.
5. `ordens_servico`: Os cartões de tarefa individuais que fluem pelo Kanban dos técnicos.

---

#- Tech Stack

 # HTML, CSS E JS.
 # PHP.
 # MySQL.

---

#- Status do Projeto
* [x] Documentação de Regras de Negócio e UX
* [ ] Design de Telas (Front-end)
* [ ] Estruturação do Banco de Dados (DDL)
* [ ] Desenvolvimento de APIs / Back-end
* [ ] Integração Front/Back
