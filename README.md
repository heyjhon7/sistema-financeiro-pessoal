# 💰 MeuControle - Sistema de Gerenciamento Financeiro Pessoal

![Java](https://img.shields.io/badge/Java-17-orange?logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.1.5-green?logo=springboot)
![React](https://img.shields.io/badge/React-18.2.0-blue?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0.2-blue?logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?logo=postgresql)

> Sistema completo de gestão financeira pessoal com controle de lançamentos, orçamentos, extratos e dashboard interativo.

---

## 📋 Índice

- [Sobre o Projeto](#1-introdução)
- [Funcionalidades](#funcionalidades-principais)
- [Tecnologias](#tecnologias-utilizadas)
- [Arquitetura](#6-arquitetura-de-software)
- [Banco de Dados](#5-banco-de-dados)
- [Como Executar](#como-executar)
- [Documentação Completa](#documentação-técnica-completa)

---

## 🎯 Funcionalidades Principais

✅ **Gestão de Bancos e Contas** - Cadastro e controle de múltiplas instituições e contas  
✅ **Lançamentos Financeiros** - Registro de receitas e despesas com atualização automática de saldos  
✅ **Gestão de Pessoas** - Cadastro de pessoas físicas e jurídicas  
✅ **Orçamentos** - Definição e acompanhamento de metas por categoria  
✅ **Geração de Extratos** - Relatórios detalhados por período  
✅ **Dashboard Interativo** - Painéis com indicadores e gráficos

---

## 🚀 Tecnologias Utilizadas

### Backend
- **Java 17** - Linguagem de programação
- **Spring Boot 3.1.5** - Framework enterprise
- **Spring Data JPA** - Persistência de dados
- **H2/PostgreSQL** - Banco de dados
- **JWT** - Autenticação stateless
- **Maven** - Gerenciamento de dependências

### Frontend
- **React 18.2.0** - Biblioteca UI
- **TypeScript 5.0.2** - Tipagem estática
- **Vite 4.4.5** - Build tool
- **Styled Components** - Estilização CSS-in-JS
- **Axios** - Cliente HTTP
- **Recharts** - Visualização de dados

---

## 💻 Como Executar

### Pré-requisitos
- Java JDK 17+
- Node.js 18+
- Maven 3.8+

### Backend
\\\ash
cd backend
mvn spring-boot:run
# Acesso: http://localhost:8080
\\\

### Frontend
\\\ash
cd frontend
npm install
npm run dev
# Acesso: http://localhost:5173
\\\

---

## 📊 Preview do Sistema

### Dashboard
O painel principal apresenta indicadores financeiros consolidados, gráficos de receitas e despesas, e lançamentos recentes.

### Gestão de Lançamentos
Interface intuitiva para registro de movimentações financeiras com atualização automática de saldos.

---

## 📚 Documentação Técnica Completa

A seguir, a documentação técnica acadêmica completa do sistema MeuControle.

---


# DOCUMENTAÃ‡ÃƒO TÃ‰CNICA DO SISTEMA MEUCONTROLE

**Sistema de Gerenciamento Financeiro Pessoal**

---

## SUMÃRIO

1. [IntroduÃ§Ã£o](#1-introduÃ§Ã£o)
   - 1.1 [ApresentaÃ§Ã£o do Sistema](#11-apresentaÃ§Ã£o-do-sistema)
   - 1.2 [Contexto e Justificativa](#12-contexto-e-justificativa)
   - 1.3 [Objetivos](#13-objetivos)
   - 1.4 [Escopo do Projeto](#14-escopo-do-projeto)
   - 1.5 [OrganizaÃ§Ã£o do Documento](#15-organizaÃ§Ã£o-do-documento)

2. [Levantamento de Requisitos](#2-levantamento-de-requisitos)
   - 2.1 [Requisitos Funcionais](#21-requisitos-funcionais)
   - 2.2 [Requisitos NÃ£o Funcionais](#22-requisitos-nÃ£o-funcionais)
   - 2.3 [Regras de NegÃ³cio](#23-regras-de-negÃ³cio)
   - 2.4 [RestriÃ§Ãµes do Sistema](#24-restriÃ§Ãµes-do-sistema)

3. [Modelagem UML](#3-modelagem-uml)
   - 3.1 [Diagrama de Casos de Uso](#31-diagrama-de-casos-de-uso)
   - 3.2 [DescriÃ§Ã£o dos Casos de Uso](#32-descriÃ§Ã£o-dos-casos-de-uso)
   - 3.3 [Diagrama de Classes](#33-diagrama-de-classes)
   - 3.4 [DicionÃ¡rio de Classes](#34-dicionÃ¡rio-de-classes)
   - 3.5 [Diagramas de SequÃªncia](#35-diagramas-de-sequÃªncia)
   - 3.6 [Diagramas de Atividades](#36-diagramas-de-atividades)
   - 3.7 [Diagrama de MÃ¡quina de Estados](#37-diagrama-de-mÃ¡quina-de-estados)

4. [ExperiÃªncia do UsuÃ¡rio (UX)](#4-experiÃªncia-do-usuÃ¡rio-ux)
   - 4.1 [Personas](#41-personas)
   - 4.2 [CenÃ¡rios de Uso](#42-cenÃ¡rios-de-uso)
   - 4.3 [NavegaÃ§Ã£o](#43-navegaÃ§Ã£o)
   - 4.4 [Wireframes](#44-wireframes)
   - 4.5 [ProtÃ³tipos](#45-protÃ³tipos)

5. [Banco de Dados](#5-banco-de-dados)
   - 5.1 [Modelo Entidade-Relacionamento](#51-modelo-entidade-relacionamento)
   - 5.2 [Modelo LÃ³gico](#52-modelo-lÃ³gico)
   - 5.3 [DescriÃ§Ã£o das Tabelas](#53-descriÃ§Ã£o-das-tabelas)
   - 5.4 [Regras de Integridade](#54-regras-de-integridade)
   - 5.5 [Scripts SQL](#55-scripts-sql)
   - 5.6 [Mapeamento Objeto-Relacional](#56-mapeamento-objeto-relacional)

6. [Arquitetura de Software](#6-arquitetura-de-software)
   - 6.1 [VisÃ£o Geral da Arquitetura](#61-visÃ£o-geral-da-arquitetura)
   - 6.2 [Backend](#62-backend)
   - 6.3 [Frontend](#63-frontend)
   - 6.4 [SeguranÃ§a](#64-seguranÃ§a)
   - 6.5 [Fluxo de AutenticaÃ§Ã£o](#65-fluxo-de-autenticaÃ§Ã£o)
   - 6.6 [ImplantaÃ§Ã£o](#66-implantaÃ§Ã£o)
   - 6.7 [Fluxo de Dados](#67-fluxo-de-dados)

7. [ConclusÃ£o](#7-conclusÃ£o)

8. [ReferÃªncias](#8-referÃªncias)

---

# 1. INTRODUÃ‡ÃƒO

## 1.1 ApresentaÃ§Ã£o do Sistema

O **MeuControle** Ã© um sistema de gerenciamento financeiro pessoal desenvolvido para auxiliar pessoas fÃ­sicas no controle de suas finanÃ§as. O sistema oferece funcionalidades completas para registro e acompanhamento de movimentaÃ§Ãµes financeiras, gestÃ£o de contas bancÃ¡rias, controle de receitas e despesas, definiÃ§Ã£o de orÃ§amentos e geraÃ§Ã£o de relatÃ³rios financeiros detalhados.

Desenvolvido com tecnologias modernas e seguindo boas prÃ¡ticas de engenharia de software, o MeuControle apresenta uma arquitetura robusta baseada em microsserviÃ§os, com separaÃ§Ã£o clara entre backend e frontend, garantindo escalabilidade, manutenibilidade e seguranÃ§a.

O sistema permite que o usuÃ¡rio mantenha um controle centralizado de mÃºltiplas contas bancÃ¡rias, registre lanÃ§amentos financeiros vinculados a pessoas (fÃ­sicas ou jurÃ­dicas), estabeleÃ§a metas orÃ§amentÃ¡rias por categoria e visualize relatÃ³rios consolidados atravÃ©s de um painel de controle intuitivo.

## 1.2 Contexto e Justificativa

A gestÃ£o financeira pessoal Ã© uma necessidade crescente na sociedade contemporÃ¢nea. Com o aumento da complexidade das relaÃ§Ãµes financeiras e a diversificaÃ§Ã£o de contas e investimentos, torna-se essencial dispor de ferramentas que permitam um controle eficaz das finanÃ§as pessoais.

Muitas pessoas enfrentam dificuldades para:
- Controlar mÃºltiplas contas bancÃ¡rias simultaneamente
- Acompanhar receitas e despesas de forma organizada
- Estabelecer e monitorar orÃ§amentos mensais
- Visualizar de forma consolidada sua situaÃ§Ã£o financeira
- Gerar relatÃ³rios e extratos para anÃ¡lise temporal

O MeuControle foi desenvolvido para atender essas necessidades, oferecendo uma soluÃ§Ã£o integrada, segura e de fÃ¡cil utilizaÃ§Ã£o para o gerenciamento financeiro pessoal.

## 1.3 Objetivos

### 1.3.1 Objetivo Geral

Desenvolver um sistema web completo para gerenciamento financeiro pessoal que permita aos usuÃ¡rios controlar suas finanÃ§as de forma eficiente, segura e intuitiva.

### 1.3.2 Objetivos EspecÃ­ficos

- **OE01**: Implementar funcionalidades de cadastro e gerenciamento de bancos e contas bancÃ¡rias
- **OE02**: Permitir o registro e controle de lanÃ§amentos financeiros (receitas e despesas)
- **OE03**: Possibilitar a gestÃ£o de pessoas (fÃ­sicas e jurÃ­dicas) envolvidas nas transaÃ§Ãµes
- **OE04**: Fornecer mecanismos de definiÃ§Ã£o e acompanhamento de orÃ§amentos por categoria
- **OE05**: Gerar extratos financeiros detalhados por perÃ­odo e conta
- **OE06**: Disponibilizar um painel de controle com indicadores financeiros consolidados
- **OE07**: Garantir a seguranÃ§a dos dados atravÃ©s de autenticaÃ§Ã£o e autorizaÃ§Ã£o
- **OE08**: Manter a integridade dos dados atravÃ©s de validaÃ§Ãµes e restriÃ§Ãµes
- **OE09**: Oferecer interface responsiva e intuitiva para o usuÃ¡rio final
- **OE10**: Assegurar a consistÃªncia dos saldos atravÃ©s de cÃ¡lculos automatizados

## 1.4 Escopo do Projeto

### 1.4.1 Dentro do Escopo

O sistema MeuControle compreende as seguintes funcionalidades:

**GestÃ£o de Bancos**
- Cadastro, consulta, atualizaÃ§Ã£o e exclusÃ£o de bancos
- Controle de cÃ³digo e nome da instituiÃ§Ã£o bancÃ¡ria

**GestÃ£o de Contas**
- Cadastro de contas bancÃ¡rias vinculadas a bancos
- Controle de saldo automÃ¡tico
- Consulta de movimentaÃ§Ãµes por conta

**GestÃ£o de Pessoas**
- Cadastro de pessoas fÃ­sicas (PF) e jurÃ­dicas (PJ)
- ValidaÃ§Ã£o de documentos (CPF/CNPJ)
- VinculaÃ§Ã£o a lanÃ§amentos financeiros

**GestÃ£o de LanÃ§amentos**
- Registro de receitas e despesas
- VinculaÃ§Ã£o a contas e pessoas
- AtualizaÃ§Ã£o automÃ¡tica de saldos
- Consulta e filtros de lanÃ§amentos

**GestÃ£o de OrÃ§amentos**
- DefiniÃ§Ã£o de metas orÃ§amentÃ¡rias por categoria
- Controle de perÃ­odos (data inÃ­cio e fim)
- Acompanhamento de limites estabelecidos

**GeraÃ§Ã£o de Extratos**
- RelatÃ³rios financeiros por conta e perÃ­odo
- TotalizaÃ§Ã£o de receitas e despesas
- CÃ¡lculo de saldo final

**Painel de Controle (Dashboard)**
- VisualizaÃ§Ã£o consolidada de indicadores
- GrÃ¡ficos de receitas e despesas
- Listagem de lanÃ§amentos recentes

**SeguranÃ§a e AutenticaÃ§Ã£o**
- Sistema de login com autenticaÃ§Ã£o JWT
- Registro de novos usuÃ¡rios
- ProteÃ§Ã£o de rotas e endpoints

### 1.4.2 Fora do Escopo

As seguintes funcionalidades nÃ£o estÃ£o contempladas nesta versÃ£o:
- IntegraÃ§Ã£o com APIs bancÃ¡rias (Open Banking)
- ConciliaÃ§Ã£o bancÃ¡ria automÃ¡tica
- CategorizaÃ§Ã£o automÃ¡tica de lanÃ§amentos
- MÃºltiplos usuÃ¡rios com compartilhamento de dados
- Aplicativo mobile nativo
- ImportaÃ§Ã£o de arquivos OFX/CSV
- NotificaÃ§Ãµes por e-mail ou SMS
- RelatÃ³rios em PDF (apenas visualizaÃ§Ã£o web)

## 1.5 OrganizaÃ§Ã£o do Documento

Este documento estÃ¡ organizado em oito capÃ­tulos principais:

**CapÃ­tulo 1 - IntroduÃ§Ã£o**: Apresenta o sistema, contexto, objetivos e escopo do projeto.

**CapÃ­tulo 2 - Levantamento de Requisitos**: Detalha os requisitos funcionais, nÃ£o funcionais e regras de negÃ³cio do sistema.

**CapÃ­tulo 3 - Modelagem UML**: Apresenta os diagramas UML completos, incluindo casos de uso, classes, sequÃªncia, atividades e mÃ¡quina de estados.

**CapÃ­tulo 4 - ExperiÃªncia do UsuÃ¡rio (UX)**: Descreve personas, cenÃ¡rios de uso, navegaÃ§Ã£o, wireframes e protÃ³tipos.

**CapÃ­tulo 5 - Banco de Dados**: Documenta o modelo de dados, tabelas, regras de integridade e scripts SQL.

**CapÃ­tulo 6 - Arquitetura de Software**: Explica a arquitetura do sistema, incluindo backend, frontend, seguranÃ§a e fluxo de dados.

**CapÃ­tulo 7 - ConclusÃ£o**: Resume os objetivos alcanÃ§ados e consideraÃ§Ãµes finais.

**CapÃ­tulo 8 - ReferÃªncias**: Lista as referÃªncias bibliogrÃ¡ficas e documentaÃ§Ãµes consultadas.

---

# 2. LEVANTAMENTO DE REQUISITOS

## 2.1 Requisitos Funcionais

Os requisitos funcionais descrevem as funcionalidades que o sistema deve oferecer aos usuÃ¡rios.

### 2.1.1 GestÃ£o de Bancos

**RF01 - Cadastrar Banco**
- O sistema deve permitir o cadastro de bancos com nome e cÃ³digo Ãºnico.
- **Prioridade**: Alta
- **Entrada**: Nome do banco, cÃ³digo do banco
- **SaÃ­da**: ConfirmaÃ§Ã£o de cadastro

**RF02 - Listar Bancos**
- O sistema deve listar todos os bancos cadastrados.
- **Prioridade**: Alta
- **SaÃ­da**: Lista com ID, nome e cÃ³digo dos bancos

**RF03 - Consultar Banco**
- O sistema deve permitir consultar um banco especÃ­fico por ID.
- **Prioridade**: MÃ©dia
- **Entrada**: ID do banco
- **SaÃ­da**: Detalhes do banco

**RF04 - Atualizar Banco**
- O sistema deve permitir atualizar os dados de um banco existente.
- **Prioridade**: MÃ©dia
- **Entrada**: ID do banco, novos dados
- **SaÃ­da**: ConfirmaÃ§Ã£o de atualizaÃ§Ã£o

**RF05 - Excluir Banco**
- O sistema deve permitir excluir um banco, desde que nÃ£o possua contas vinculadas.
- **Prioridade**: MÃ©dia
- **Entrada**: ID do banco
- **SaÃ­da**: ConfirmaÃ§Ã£o de exclusÃ£o ou mensagem de erro

### 2.1.2 GestÃ£o de Contas

**RF06 - Cadastrar Conta**
- O sistema deve permitir o cadastro de contas bancÃ¡rias vinculadas a um banco.
- **Prioridade**: Alta
- **Entrada**: DescriÃ§Ã£o, nÃºmero da conta, saldo inicial, ID do banco
- **SaÃ­da**: ConfirmaÃ§Ã£o de cadastro

**RF07 - Listar Contas**
- O sistema deve listar todas as contas cadastradas com seus saldos atuais.
- **Prioridade**: Alta
- **SaÃ­da**: Lista de contas com ID, descriÃ§Ã£o, nÃºmero, saldo e banco

**RF08 - Consultar Conta**
- O sistema deve permitir consultar uma conta especÃ­fica por ID.
- **Prioridade**: MÃ©dia
- **Entrada**: ID da conta
- **SaÃ­da**: Detalhes da conta incluindo saldo

**RF09 - Atualizar Conta**
- O sistema deve permitir atualizar os dados de uma conta existente.
- **Prioridade**: MÃ©dia
- **Entrada**: ID da conta, novos dados
- **SaÃ­da**: ConfirmaÃ§Ã£o de atualizaÃ§Ã£o

**RF10 - Excluir Conta**
- O sistema deve permitir excluir uma conta, desde que nÃ£o possua lanÃ§amentos vinculados.
- **Prioridade**: MÃ©dia
- **Entrada**: ID da conta
- **SaÃ­da**: ConfirmaÃ§Ã£o de exclusÃ£o ou mensagem de erro

**RF11 - Atualizar Saldo Automaticamente**
- O sistema deve atualizar automaticamente o saldo da conta ao criar, atualizar ou excluir lanÃ§amentos.
- **Prioridade**: Alta
- **Processamento**: AutomÃ¡tico (transparente ao usuÃ¡rio)

### 2.1.3 GestÃ£o de Pessoas

**RF12 - Cadastrar Pessoa**
- O sistema deve permitir o cadastro de pessoas fÃ­sicas ou jurÃ­dicas.
- **Prioridade**: Alta
- **Entrada**: Nome, documento (CPF/CNPJ), tipo (PF/PJ)
- **SaÃ­da**: ConfirmaÃ§Ã£o de cadastro

**RF13 - Listar Pessoas**
- O sistema deve listar todas as pessoas cadastradas.
- **Prioridade**: Alta
- **SaÃ­da**: Lista com ID, nome, documento e tipo

**RF14 - Consultar Pessoa**
- O sistema deve permitir consultar uma pessoa especÃ­fica por ID.
- **Prioridade**: MÃ©dia
- **Entrada**: ID da pessoa
- **SaÃ­da**: Detalhes da pessoa

**RF15 - Atualizar Pessoa**
- O sistema deve permitir atualizar os dados de uma pessoa existente.
- **Prioridade**: MÃ©dia
- **Entrada**: ID da pessoa, novos dados
- **SaÃ­da**: ConfirmaÃ§Ã£o de atualizaÃ§Ã£o

**RF16 - Excluir Pessoa**
- O sistema deve permitir excluir uma pessoa, desde que nÃ£o possua lanÃ§amentos vinculados.
- **Prioridade**: MÃ©dia
- **Entrada**: ID da pessoa
- **SaÃ­da**: ConfirmaÃ§Ã£o de exclusÃ£o ou mensagem de erro

### 2.1.4 GestÃ£o de LanÃ§amentos

**RF17 - Cadastrar LanÃ§amento**
- O sistema deve permitir o registro de lanÃ§amentos financeiros (receitas ou despesas).
- **Prioridade**: Alta
- **Entrada**: DescriÃ§Ã£o, valor, data, tipo (RECEITA/DESPESA), ID da conta, ID da pessoa
- **SaÃ­da**: ConfirmaÃ§Ã£o de cadastro e atualizaÃ§Ã£o do saldo da conta

**RF18 - Listar LanÃ§amentos**
- O sistema deve listar todos os lanÃ§amentos cadastrados.
- **Prioridade**: Alta
- **SaÃ­da**: Lista de lanÃ§amentos com detalhes completos

**RF19 - Consultar LanÃ§amento**
- O sistema deve permitir consultar um lanÃ§amento especÃ­fico por ID.
- **Prioridade**: MÃ©dia
- **Entrada**: ID do lanÃ§amento
- **SaÃ­da**: Detalhes do lanÃ§amento

**RF20 - Atualizar LanÃ§amento**
- O sistema deve permitir atualizar um lanÃ§amento existente, recalculando o saldo.
- **Prioridade**: Alta
- **Entrada**: ID do lanÃ§amento, novos dados
- **SaÃ­da**: ConfirmaÃ§Ã£o de atualizaÃ§Ã£o e novo saldo

**RF21 - Excluir LanÃ§amento**
- O sistema deve permitir excluir um lanÃ§amento, recalculando o saldo da conta.
- **Prioridade**: Alta
- **Entrada**: ID do lanÃ§amento
- **SaÃ­da**: ConfirmaÃ§Ã£o de exclusÃ£o e novo saldo

### 2.1.5 GestÃ£o de OrÃ§amentos

**RF22 - Cadastrar OrÃ§amento**
- O sistema deve permitir definir orÃ§amentos por categoria com perÃ­odo e valor limite.
- **Prioridade**: MÃ©dia
- **Entrada**: Categoria, valor limite, data inÃ­cio, data fim
- **SaÃ­da**: ConfirmaÃ§Ã£o de cadastro

**RF23 - Listar OrÃ§amentos**
- O sistema deve listar todos os orÃ§amentos cadastrados.
- **Prioridade**: MÃ©dia
- **SaÃ­da**: Lista de orÃ§amentos com detalhes

**RF24 - Consultar OrÃ§amento**
- O sistema deve permitir consultar um orÃ§amento especÃ­fico por ID.
- **Prioridade**: Baixa
- **Entrada**: ID do orÃ§amento
- **SaÃ­da**: Detalhes do orÃ§amento

**RF25 - Atualizar OrÃ§amento**
- O sistema deve permitir atualizar os dados de um orÃ§amento existente.
- **Prioridade**: MÃ©dia
- **Entrada**: ID do orÃ§amento, novos dados
- **SaÃ­da**: ConfirmaÃ§Ã£o de atualizaÃ§Ã£o

**RF26 - Excluir OrÃ§amento**
- O sistema deve permitir excluir um orÃ§amento.
- **Prioridade**: Baixa
- **Entrada**: ID do orÃ§amento
- **SaÃ­da**: ConfirmaÃ§Ã£o de exclusÃ£o

### 2.1.6 GeraÃ§Ã£o de Extratos

**RF27 - Gerar Extrato**
- O sistema deve gerar extratos financeiros por conta e perÃ­odo.
- **Prioridade**: Alta
- **Entrada**: ID da conta, data inÃ­cio, data fim
- **SaÃ­da**: RelatÃ³rio com total de receitas, despesas, saldo final e detalhamento dos lanÃ§amentos

### 2.1.7 Painel de Controle

**RF28 - Visualizar Dashboard**
- O sistema deve apresentar um painel com indicadores financeiros consolidados.
- **Prioridade**: Alta
- **SaÃ­da**: Saldo total, total de receitas, total de despesas, grÃ¡ficos e lanÃ§amentos recentes

### 2.1.8 AutenticaÃ§Ã£o e AutorizaÃ§Ã£o

**RF29 - Realizar Login**
- O sistema deve permitir que usuÃ¡rios autentiquem-se com credenciais vÃ¡lidas.
- **Prioridade**: Alta
- **Entrada**: E-mail, senha
- **SaÃ­da**: Token JWT de autenticaÃ§Ã£o

**RF30 - Registrar UsuÃ¡rio**
- O sistema deve permitir o registro de novos usuÃ¡rios.
- **Prioridade**: Alta
- **Entrada**: Nome, e-mail, senha
- **SaÃ­da**: ConfirmaÃ§Ã£o de cadastro

**RF31 - Proteger Rotas**
- O sistema deve proteger todas as rotas exceto login e registro, exigindo autenticaÃ§Ã£o.
- **Prioridade**: Alta
- **Processamento**: ValidaÃ§Ã£o de token JWT

## 2.2 Requisitos NÃ£o Funcionais

Os requisitos nÃ£o funcionais especificam critÃ©rios de qualidade do sistema.

### 2.2.1 Usabilidade

**RNF01 - Interface Intuitiva**
- O sistema deve apresentar interface clara e de fÃ¡cil navegaÃ§Ã£o.
- **MÃ©trica**: UsuÃ¡rio deve conseguir executar operaÃ§Ãµes bÃ¡sicas sem treinamento formal

**RNF02 - Responsividade**
- O sistema deve ser responsivo e adaptÃ¡vel a diferentes tamanhos de tela.
- **MÃ©trica**: Compatibilidade com resoluÃ§Ãµes de 1024x768 atÃ© 1920x1080

**RNF03 - Feedback Visual**
- O sistema deve fornecer feedback visual claro para todas as aÃ§Ãµes do usuÃ¡rio.
- **MÃ©trica**: Estados de loading, mensagens de sucesso e erro visÃ­veis

**RNF04 - Acessibilidade**
- O sistema deve seguir princÃ­pios bÃ¡sicos de acessibilidade web.
- **MÃ©trica**: Contraste adequado de cores, labels em formulÃ¡rios

### 2.2.2 Desempenho

**RNF05 - Tempo de Resposta**
- O sistema deve responder Ã s requisiÃ§Ãµes em tempo aceitÃ¡vel.
- **MÃ©trica**: 95% das requisiÃ§Ãµes devem ser respondidas em menos de 2 segundos

**RNF06 - Carregamento de PÃ¡ginas**
- As pÃ¡ginas devem carregar rapidamente.
- **MÃ©trica**: Tempo de carregamento inicial inferior a 3 segundos

### 2.2.3 SeguranÃ§a

**RNF07 - AutenticaÃ§Ã£o JWT**
- O sistema deve utilizar tokens JWT para autenticaÃ§Ã£o.
- **ImplementaÃ§Ã£o**: PadrÃ£o JWT com expiraÃ§Ã£o configurÃ¡vel

**RNF08 - Criptografia de Senhas**
- As senhas devem ser armazenadas de forma criptografada.
- **ImplementaÃ§Ã£o**: Hash BCrypt ou similar

**RNF09 - ValidaÃ§Ã£o de Entrada**
- Todos os dados de entrada devem ser validados.
- **ImplementaÃ§Ã£o**: ValidaÃ§Ãµes no backend e frontend

**RNF10 - ProteÃ§Ã£o CSRF**
- O sistema deve estar protegido contra ataques CSRF.
- **ImplementaÃ§Ã£o**: ConfiguraÃ§Ãµes de seguranÃ§a do Spring Security

### 2.2.4 Confiabilidade

**RNF11 - Integridade de Dados**
- O sistema deve garantir a integridade dos dados atravÃ©s de transaÃ§Ãµes.
- **ImplementaÃ§Ã£o**: TransaÃ§Ãµes ACID no banco de dados

**RNF12 - Tratamento de Erros**
- O sistema deve tratar adequadamente erros e exceÃ§Ãµes.
- **ImplementaÃ§Ã£o**: Global Exception Handler no backend

**RNF13 - ConsistÃªncia de Saldos**
- Os saldos devem sempre refletir corretamente os lanÃ§amentos.
- **ImplementaÃ§Ã£o**: CÃ¡lculo transacional de saldos

### 2.2.5 Manutenibilidade

**RNF14 - Arquitetura em Camadas**
- O sistema deve seguir arquitetura em camadas bem definidas.
- **ImplementaÃ§Ã£o**: SeparaÃ§Ã£o Controller/Service/Repository

**RNF15 - CÃ³digo Limpo**
- O cÃ³digo deve seguir boas prÃ¡ticas e padrÃµes de codificaÃ§Ã£o.
- **ImplementaÃ§Ã£o**: Nomenclatura clara, mÃ©todos coesos, baixo acoplamento

**RNF16 - DocumentaÃ§Ã£o de CÃ³digo**
- O cÃ³digo deve conter comentÃ¡rios e documentaÃ§Ã£o adequada.
- **ImplementaÃ§Ã£o**: JavaDoc e comentÃ¡rios explicativos

### 2.2.6 Portabilidade

**RNF17 - IndependÃªncia de Plataforma**
- O sistema deve ser executÃ¡vel em diferentes sistemas operacionais.
- **ImplementaÃ§Ã£o**: AplicaÃ§Ã£o Java (JVM) e aplicaÃ§Ã£o web

**RNF18 - Banco de Dados ConfigurÃ¡vel**
- O sistema deve suportar diferentes bancos de dados relacionais.
- **ImplementaÃ§Ã£o**: JPA/Hibernate com configuraÃ§Ã£o externalizada

## 2.3 Regras de NegÃ³cio

As regras de negÃ³cio definem as lÃ³gicas e restriÃ§Ãµes do domÃ­nio da aplicaÃ§Ã£o.

**RN01 - Unicidade de CÃ³digo de Banco**
- Cada banco deve ter um cÃ³digo Ãºnico no sistema.
- **ValidaÃ§Ã£o**: Constraint UNIQUE na coluna codigo

**RN02 - Unicidade de Documento de Pessoa**
- Cada pessoa deve ter um documento (CPF/CNPJ) Ãºnico no sistema.
- **ValidaÃ§Ã£o**: Constraint UNIQUE na coluna documento

**RN03 - Tipo de LanÃ§amento**
- LanÃ§amentos devem ser classificados exclusivamente como RECEITA ou DESPESA.
- **ValidaÃ§Ã£o**: Enum ou validaÃ§Ã£o de valores permitidos

**RN04 - Tipo de Pessoa**
- Pessoas devem ser classificadas exclusivamente como PF (Pessoa FÃ­sica) ou PJ (Pessoa JurÃ­dica).
- **ValidaÃ§Ã£o**: Enum ou validaÃ§Ã£o de valores permitidos

**RN05 - AtualizaÃ§Ã£o de Saldo em Receita**
- Ao registrar uma RECEITA, o saldo da conta deve ser incrementado no valor do lanÃ§amento.
- **ImplementaÃ§Ã£o**: LÃ³gica em `LancamentoService.atualizarSaldo()`

**RN06 - AtualizaÃ§Ã£o de Saldo em Despesa**
- Ao registrar uma DESPESA, o saldo da conta deve ser decrementado no valor do lanÃ§amento.
- **ImplementaÃ§Ã£o**: LÃ³gica em `LancamentoService.atualizarSaldo()`

**RN07 - ReversÃ£o de Saldo na AtualizaÃ§Ã£o**
- Ao atualizar um lanÃ§amento, o sistema deve reverter o saldo anterior antes de aplicar o novo valor.
- **ImplementaÃ§Ã£o**: LÃ³gica transacional em `LancamentoService.update()`

**RN08 - ReversÃ£o de Saldo na ExclusÃ£o**
- Ao excluir um lanÃ§amento, o sistema deve reverter o impacto no saldo da conta.
- **ImplementaÃ§Ã£o**: LÃ³gica em `LancamentoService.delete()`

**RN09 - RestriÃ§Ã£o de ExclusÃ£o de Banco com Contas**
- NÃ£o Ã© permitido excluir um banco que possua contas vinculadas.
- **ImplementaÃ§Ã£o**: ON DELETE RESTRICT na FK banco_id

**RN10 - RestriÃ§Ã£o de ExclusÃ£o de Conta com LanÃ§amentos**
- NÃ£o Ã© permitido excluir uma conta que possua lanÃ§amentos vinculados.
- **ImplementaÃ§Ã£o**: ON DELETE RESTRICT na FK conta_id

**RN11 - RestriÃ§Ã£o de ExclusÃ£o de Pessoa com LanÃ§amentos**
- NÃ£o Ã© permitido excluir uma pessoa que possua lanÃ§amentos vinculados.
- **ImplementaÃ§Ã£o**: ON DELETE RESTRICT na FK pessoa_id

**RN12 - VinculaÃ§Ã£o ObrigatÃ³ria de Conta a Banco**
- Toda conta deve estar obrigatoriamente vinculada a um banco.
- **ValidaÃ§Ã£o**: Coluna banco_id NOT NULL

**RN13 - VinculaÃ§Ã£o ObrigatÃ³ria de LanÃ§amento a Conta**
- Todo lanÃ§amento deve estar obrigatoriamente vinculado a uma conta.
- **ValidaÃ§Ã£o**: Coluna conta_id NOT NULL

**RN14 - VinculaÃ§Ã£o ObrigatÃ³ria de LanÃ§amento a Pessoa**
- Todo lanÃ§amento deve estar obrigatoriamente vinculado a uma pessoa.
- **ValidaÃ§Ã£o**: Coluna pessoa_id NOT NULL

**RN15 - Valor Positivo em LanÃ§amentos**
- O valor de lanÃ§amentos deve sempre ser positivo (a natureza Ã© definida pelo tipo).
- **ValidaÃ§Ã£o**: ValidaÃ§Ã£o em DTO e lÃ³gica de negÃ³cio

**RN16 - Data de LanÃ§amento ObrigatÃ³ria**
- Todo lanÃ§amento deve possuir uma data de lanÃ§amento.
- **ValidaÃ§Ã£o**: Coluna dataLancamento NOT NULL

**RN17 - PerÃ­odo VÃ¡lido em OrÃ§amentos**
- A data de inÃ­cio do orÃ§amento deve ser anterior ou igual Ã  data de fim.
- **ValidaÃ§Ã£o**: ValidaÃ§Ã£o em lÃ³gica de negÃ³cio

**RN18 - Valor Limite Positivo em OrÃ§amentos**
- O valor limite de um orÃ§amento deve ser positivo.
- **ValidaÃ§Ã£o**: ValidaÃ§Ã£o em DTO

**RN19 - PerÃ­odo VÃ¡lido em Extratos**
- A data de inÃ­cio do extrato deve ser anterior ou igual Ã  data de fim.
- **ValidaÃ§Ã£o**: ValidaÃ§Ã£o em lÃ³gica de negÃ³cio

**RN20 - CÃ¡lculo de Totais em Extrato**
- O extrato deve calcular corretamente total de receitas, despesas e saldo final do perÃ­odo.
- **ImplementaÃ§Ã£o**: LÃ³gica em `ExtratoService`

## 2.4 RestriÃ§Ãµes do Sistema

**REST01 - Tecnologia Backend**
- O backend deve ser desenvolvido em Java com Spring Boot versÃ£o 3.1.5 ou superior.

**REST02 - VersÃ£o Java**
- O sistema deve utilizar Java Development Kit (JDK) versÃ£o 17.

**REST03 - Tecnologia Frontend**
- O frontend deve ser desenvolvido como Single Page Application (SPA) utilizando React.

**REST04 - Banco de Dados**
- O sistema deve utilizar banco de dados relacional H2 (desenvolvimento) ou PostgreSQL (produÃ§Ã£o).

**REST05 - PersistÃªncia**
- A camada de persistÃªncia deve utilizar JPA/Hibernate.

**REST06 - AutenticaÃ§Ã£o**
- A autenticaÃ§Ã£o deve ser implementada utilizando JSON Web Tokens (JWT).

**REST07 - Arquitetura REST**
- A comunicaÃ§Ã£o entre frontend e backend deve seguir o padrÃ£o arquitetural REST.

**REST08 - Formato de Dados**
- A troca de dados entre frontend e backend deve utilizar formato JSON.

**REST09 - Sem Delete em Cascata**
- O sistema nÃ£o deve utilizar exclusÃ£o em cascata (CASCADE DELETE) para preservar integridade referencial.

**REST10 - DTOs ObrigatÃ³rios**
- Toda comunicaÃ§Ã£o com a API deve utilizar Data Transfer Objects (DTOs), nÃ£o expondo entidades diretamente.

---

**Quadro 1 - Resumo quantitativo de requisitos**

| Tipo de Requisito | Quantidade |
|-------------------|------------|
| Requisitos Funcionais | 31 |
| Requisitos NÃ£o Funcionais | 18 |
| Regras de NegÃ³cio | 20 |
| RestriÃ§Ãµes do Sistema | 10 |
| **Total** | **79** |

> **Nota**: Os requisitos e regras apresentados refletem fielmente o sistema implementado, garantindo que a documentaÃ§Ã£o corresponda exatamente ao cÃ³digo desenvolvido.

---


# 3. MODELAGEM UML

## 3.1 Diagrama de Casos de Uso

O diagrama de casos de uso apresenta uma visão geral das funcionalidades do sistema MeuControle e sua interação com o ator principal (Usuário). O sistema contempla oito casos de uso principais que cobrem todas as operações disponíveis.

**Descrição do Diagrama:**

O diagrama apresenta um único ator (Usuário) que interage com oito casos de uso principais:
1. Gerenciar Bancos
2. Gerenciar Contas
3. Gerenciar Pessoas  
4. Gerenciar Lançamentos
5. Gerenciar Orçamentos
6. Gerar Extrato
7. Visualizar Dashboard
8. Autenticar

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**
> Arquivo: diagrama_casos_uso_1764974515484.png

**Figura 1 - Diagrama de Casos de Uso**

---

### 3.1.1 Lista de Casos de Uso

**Quadro 2 - Lista completa de casos de uso**

| ID | Nome do Caso de Uso | Descrição Resumida |
|----|--------------------|--------------------|
| UC01 | Gerenciar Bancos | Permite cadastrar, consultar, atualizar e excluir bancos |
| UC02 | Gerenciar Contas | Permite cadastrar, consultar, atualizar e excluir contas bancárias |
| UC03 | Gerenciar Pessoas | Permite cadastrar, consultar, atualizar e excluir pessoas (PF/PJ) |
| UC04 | Gerenciar Lançamentos | Permite cadastrar, consultar, atualizar e excluir lançamentos financeiros |
| UC05 | Gerenciar Orçamentos | Permite cadastrar, consultar, atualizar e excluir orçamentos |
| UC06 | Gerar Extrato | Gera relatório financeiro de uma conta em um período específico |
| UC07 | Visualizar Dashboard | Exibe painel com indicadores financeiros consolidados |
| UC08 | Autenticar | Permite login e registro de usuários no sistema |

## 3.2 Descrição dos Casos de Uso

Esta seção apresenta a descrição detalhada de cada caso de uso identificado no sistema.

### UC01 - Gerenciar Bancos

**Nome:** Gerenciar Bancos

**Ator:** Usuário autenticado

**Objetivo:** Permitir o gerenciamento completo (CRUD) de instituições bancárias no sistema.

**Pré-condições:**
- Usuário deve estar autenticado no sistema
- Token JWT válido

**Pós-condições:**
- Banco cadastrado, atualizado ou excluído conforme operação
- Dados persistidos no banco de dados
- Interface atualizada com as mudanças

**Fluxo Principal (Cadastrar Banco):**
1. Usuário acessa o menu "Bancos"
2. Sistema exibe lista de bancos cadastrados
3. Usuário clica em "Novo Banco"
4. Sistema exibe formulário de cadastro
5. Usuário preenche nome e código do banco
6. Usuário confirma o cadastro
7. Sistema valida os dados (RN01)
8. Sistema envia requisição POST /api/bancos
9. Backend valida unicidade do código
10. Backend persiste o banco
11. Sistema exibe mensagem de sucesso
12. Sistema retorna à listagem atualizada

**Fluxos Alternativos:**

**FA01 - Consultar Banco:**
- No passo 2, usuário clica em um banco específico
- Sistema exibe detalhes do banco selecionado

**FA02 - Atualizar Banco:**
- No passo 2, usuário clica em editar
- Sistema carrega dados no formulário
- Usuário altera dados desejados
- Sistema valida e atualiza via PUT /api/bancos/{id}

**FA03 - Excluir Banco:**
- No passo 2, usuário clica em excluir
- Sistema solicita confirmação
- Usuário confirma exclusão
- Sistema valida se não há contas vinculadas (RN09)
- Sistema envia DELETE /api/bancos/{id}
- Sistema remove o banco

**Exceções:**

**EX01 - Código duplicado:**
- Sistema detecta código já cadastrado
- Exibe mensagem: "Código de banco já existe"
- Retorna ao formulário

**EX02 - Banco com contas vinculadas:**
- Ao tentar excluir banco com contas
- Sistema exibe: "Não é possível excluir banco com contas vinculadas"
- Operação cancelada

**EX03 - Dados inválidos:**
- Campos obrigatórios não preenchidos
- Sistema exibe mensagens de validação
- Usuário corrige e tenta novamente

**Regras de Negócio:**
- RN01: Unicidade de código de banco
- RN09: Restrição de exclusão de banco com contas

---

### UC02 - Gerenciar Contas

**Nome:** Gerenciar Contas

**Ator:** Usuário autenticado

**Objetivo:** Permitir o gerenciamento completo de contas bancárias vinculadas a bancos.

**Pré-condições:**
- Usuário autenticado
- Pelo menos um banco cadastrado

**Pós-condições:**
- Conta cadastrada, atualizada ou excluída
- Saldo inicial registrado
- Dados persistidos

**Fluxo Principal (Cadastrar Conta):**
1. Usuário acessa o menu "Contas"
2. Sistema exibe lista de contas
3. Usuário clica em "Nova Conta"
4. Sistema carrega lista de bancos disponíveis
5. Usuário preenche: descrição, número da conta, saldo inicial, banco
6. Usuário confirma cadastro
7. Sistema valida dados (RN12)
8. Sistema envia POST /api/contas
9. Backend valida banco existe
10. Backend persiste conta com saldo inicial
11. Sistema exibe sucesso
12. Retorna à listagem

**Fluxos Alternativos:**

**FA01 - Consultar Conta:**
- Usuário clica em conta específica
- Sistema exibe detalhes incluindo saldo atual

**FA02 - Atualizar Conta:**
- Usuário edita conta existente
- Altera descrição, número ou banco vinculado
- Sistema atualiza via PUT /api/contas/{id}

**FA03 - Excluir Conta:**
- Usuário solicita exclusão
- Sistema valida se não há lançamentos (RN10)
- Remove conta via DELETE /api/contas/{id}

**Exceções:**

**EX01 - Banco não existe:**
- Sistema exibe erro ao selecionar banco inválido
- Recarrega lista de bancos

**EX02 - Conta com lançamentos:**
- Ao tentar excluir conta com lançamentos
- Sistema exibe: "Conta possui lançamentos vinculados"
- Exclusão bloqueada

**EX03 - Saldo inicial inválido:**
- Saldo não numérico ou negativo
- Sistema solicita correção

**Regras de Negócio:**
- RN10: Restrição de exclusão de conta com lançamentos
- RN12: Vinculação obrigatória de conta a banco

---

### UC03 - Gerenciar Pessoas

**Nome:** Gerenciar Pessoas

**Ator:** Usuário autenticado

**Objetivo:** Gerenciar cadastro de pessoas físicas e jurídicas envolvidas nas transações.

**Pré-condições:**
- Usuário autenticado

**Pós-condições:**
- Pessoa cadastrada, atualizada ou excluída
- Dados de documento validados

**Fluxo Principal (Cadastrar Pessoa):**
1. Usuário acessa "Pessoas"
2. Sistema lista pessoas cadastradas
3. Usuário clica em "Nova Pessoa"
4. Sistema exibe formulário
5. Usuário preenche: nome, documento (CPF/CNPJ), tipo (PF/PJ)
6. Usuário confirma
7. Sistema valida documento único (RN02)
8. Sistema valida tipo (RN04)
9. POST /api/pessoas
10. Backend persiste pessoa
11. Sucesso exibido
12. Retorna à lista

**Fluxos Alternativos:**

**FA01 - Atualizar Pessoa:**
- Edita dados de pessoa existente
- PUT /api/pessoas/{id}

**FA02 - Excluir Pessoa:**
- Valida ausência de lançamentos (RN11)
- DELETE /api/pessoas/{id}

**Exceções:**

**EX01 - Documento duplicado:**
- CPF/CNPJ já cadastrado
- Mensagem de erro exibida

**EX02 - Pessoa com lançamentos:**
- Exclusão bloqueada
- Mensagem informativa

**EX03 - Tipo inválido:**
- Tipo diferente de PF ou PJ
- Validação impede cadastro

**Regras de Negócio:**
- RN02: Unicidade de documento
- RN04: Tipo de pessoa (PF/PJ)
- RN11: Restrição de exclusão com lançamentos

---

### UC04 - Gerenciar Lançamentos

**Nome:** Gerenciar Lançamentos

**Ator:** Usuário autenticado

**Objetivo:** Registrar e gerenciar movimentações financeiras (receitas e despesas) com atualização automática de saldos.

**Pré-condições:**
- Usuário autenticado
- Pelo menos uma conta cadastrada
- Pelo menos uma pessoa cadastrada

**Pós-condições:**
- Lançamento registrado/atualizado/excluído
- Saldo da conta atualizado automaticamente
- Transação persistida

**Fluxo Principal (Cadastrar Lançamento):**
1. Usuário acessa "Lançamentos"
2. Sistema exibe lista de lançamentos
3. Usuário clica "Novo Lançamento"
4. Sistema carrega contas e pessoas disponíveis
5. Usuário preenche: descrição, valor, data, tipo (RECEITA/DESPESA), conta, pessoa
6. Usuário confirma
7. Sistema valida dados (RN03, RN13, RN14, RN15, RN16)
8. POST /api/lancamentos
9. Backend inicia transação
10. Backend persiste lançamento
11. Backend atualiza saldo da conta (RN05 ou RN06)
12. Backend commit da transação
13. Sistema exibe sucesso
14. Retorna à lista atualizada

**Fluxos Alternativos:**

**FA01 - Atualizar Lançamento:**
- Usuário edita lançamento existente
- Sistema reverte saldo anterior (RN07)
- Aplica novo valores
- Recalcula saldo
- PUT /api/lancamentos/{id}

**FA02 - Excluir Lançamento:**
- Usuário solicita exclusão
- Sistema confirma
- Reverte impacto no saldo (RN08)
- DELETE /api/lancamentos/{id}

**FA03 - Filtrar Lançamentos:**
- Usuário filtra por período, conta ou tipo
- Sistema exibe resultados filtrados

**Exceções:**

**EX01 - Conta inexistente:**
- Conta selecionada não encontrada
- Erro exibido

**EX02 - Pessoa inexistente:**
- Pessoa selecionada não encontrada
- Erro exibido

**EX03 - Valor inválido:**
- Valor negativo ou zero
- Validação impede cadastro

**EX04 - Tipo inválido:**
- Tipo diferente de RECEITA/DESPESA
- Validação bloqueia

**EX05 - Erro na atualização de saldo:**
- Falha na transação
- Rollback automático
- Lançamento não persistido

**Regras de Negócio:**
- RN03: Tipo de lançamento
- RN05: Atualização de saldo em receita
- RN06: Atualização de saldo em despesa
- RN07: Reversão de saldo na atualização
- RN08: Reversão de saldo na exclusão
- RN13: Vinculação obrigatória a conta
- RN14: Vinculação obrigatória a pessoa
- RN15: Valor positivo
- RN16: Data obrigatória

---

### UC05 - Gerenciar Orçamentos

**Nome:** Gerenciar Orçamentos

**Ator:** Usuário autenticado

**Objetivo:** Definir e acompanhar metas orçamentárias por categoria e período.

**Pré-condições:**
- Usuário autenticado

**Pós-condições:**
- Orçamento cadastrado, atualizado ou excluído
- Metas definidas por período

**Fluxo Principal (Cadastrar Orçamento):**
1. Usuário acessa "Orçamentos"
2. Sistema lista orçamentos
3. Usuário clica "Novo Orçamento"
4. Sistema exibe formulário
5. Usuário preenche: categoria, valor limite, data início, data fim
6. Usuário confirma
7. Sistema valida período (RN17)
8. Sistema valida valor (RN18)
9. POST /api/orcamentos
10. Backend persiste orçamento
11. Sucesso exibido

**Fluxos Alternativos:**

**FA01 - Atualizar Orçamento:**
- Edita orçamento existente
- PUT /api/orcamentos/{id}

**FA02 - Excluir Orçamento:**
- Remove orçamento
- DELETE /api/orcamentos/{id}

**Exceções:**

**EX01 - Período inválido:**
- Data fim anterior à data início
- Validação impede cadastro

**EX02 - Valor negativo:**
- Valor limite menor ou igual a zero
- Erro de validação

**Regras de Negócio:**
- RN17: Período válido
- RN18: Valor limite positivo

---

### UC06 - Gerar Extrato

**Nome:** Gerar Extrato

**Ator:** Usuário autenticado

**Objetivo:** Gerar relatório financeiro detalhado de uma conta em um período específico.

**Pré-condições:**
- Usuário autenticado
- Pelo menos uma conta com lançamentos

**Pós-condições:**
- Extrato gerado e persistido
- Totais calculados corretamente
- Relatório exibido ao usuário

**Fluxo Principal:**
1. Usuário acessa "Extratos"
2. Sistema exibe formulário de geração
3. Usuário seleciona conta (opcional)
4. Usuário define data início e data fim
5. Usuário clica "Gerar Extrato"
6. Sistema valida período (RN19)
7. POST /api/extratos/gerar
8. Backend busca lançamentos no período
9. Backend filtra por conta (se especificada)
10. Backend calcula total de receitas
11. Backend calcula total de despesas
12. Backend calcula saldo final (RN20)
13. Backend persiste registro do extrato
14. Sistema exibe relatório com:
    - Cabeçalho (conta, período)
    - Total de receitas
    - Total de despesas
    - Saldo do período
    - Detalhamento de lançamentos
15. Usuário visualiza/exporta extrato

**Fluxos Alternativos:**

**FA01 - Extrato de todas as contas:**
- Usuário não seleciona conta específica
- Sistema gera extrato consolidado

**FA02 - Exportar PDF:**
- Após geração, usuário exporta em PDF
- Sistema gera documento formatado

**Exceções:**

**EX01 - Período inválido:**
- Data fim anterior à data início
- Erro de validação

**EX02 - Nenhum lançamento encontrado:**
- Período sem movimentações
- Extrato exibido com totais zeros

**Regras de Negócio:**
- RN19: Período válido
- RN20: Cálculo correto de totais

---

### UC07 - Visualizar Dashboard

**Nome:** Visualizar Dashboard

**Ator:** Usuário autenticado

**Objetivo:** Exibir painel com indicadores financeiros consolidados e visualizações gráficas.

**Pré-condições:**
- Usuário autenticado

**Pós-condições:**
- Dashboard carregado com dados atualizados
- Indicadores calculados
- Gráficos renderizados

**Fluxo Principal:**
1. Usuário acessa sistema (após login)
2. Sistema redireciona para "/dashboard"
3. Sistema carrega dados:
   - GET /api/contas (para saldo total)
   - GET /api/lancamentos (para receitas/despesas)
4. Sistema calcula indicadores:
   - Saldo total (soma de todas as contas)
   - Total de receitas
   - Total de despesas
5. Sistema agrupa dados por mês/categoria
6. Sistema renderiza:
   - Cards com KPIs (saldo, receitas, despesas)
   - Gráfico de barras (receitas/despesas por período)
   - Tabela de lançamentos recentes (últimos 5)
7. Dashboard exibido ao usuário

**Fluxos Alternativos:**

**FA01 - Atualizar dados:**
- Usuário atualiza página
- Sistema recarrega dados em tempo real

**FA02 - Navegar para detalhes:**
- Usuário clica em lançamento recente
- Sistema redireciona para página de lançamentos

**Exceções:**

**EX01 - Erro ao carregar dados:**
- API indisponível
- Mensagem de erro exibida
- Retry automático

**EX02 - Sem dados cadastrados:**
- Usuário novo sem lançamentos
- Dashboard exibe estado vazio
- Sugest ões de primeiros passos

---

### UC08 - Autenticar

**Nome:** Autenticar

**Ator:** Usuário (não autenticado)

**Objetivo:** Permitir login de usuários existentes e registro de novos usuários.

**Pré-condições:**
- Nenhuma (rota pública)

**Pós-condições:**
- Token JWT gerado e armazenado
- Usuário autenticado no sistema
- Redirecionamento para dashboard

**Fluxo Principal (Login):**
1. Usuário acessa "/login"
2. Sistema exibe formulário de login
3. Usuário preenche e-mail e senha
4. Usuário clica em "Entrar"
5. Sistema envia POST /api/auth/login
6. Backend valida credenciais
7. Backend gera token JWT
8. Sistema armazena token no localStorage
9. Sistema redireciona para "/dashboard"
10. Usuário autenticado com sucesso

**Fluxos Alternativos:**

**FA01 - Registro de novo usuário:**
- No passo 1, usuário clica em "Criar conta"
- Sistema exibe formulário de registro
- Usuário preenche: nome, e-mail, senha
- POST /api/auth/register
- Backend valida e-mail único
- Backend criptografa senha
- Backend persiste usuário
- Sistema exibe sucesso
- Usuário redirecionado para login

**FA02 - Logout:**
- Usuário autenticado clica em "Sair"
- Sistema remove token do localStorage
- Redireciona para "/login"

**Exceções:**

**EX01 - Credenciais inválidas:**
- E-mail ou senha incorretos
- Sistema exibe: "Credenciais inválidas"
- Usuário permanece na tela de login

**EX02 - E-mail já cadastrado:**
- No registro, e-mail duplicado
- Sistema exibe erro
- Usuário corrige ou faz login

**EX03 - Token expirado:**
- Durante navegação, token expira
- Sistema detecta erro 401
- Redireciona para login
- Mensagem: "Sessão expirada"

**Regras de Negócio:**
- Senha deve ser armazenada criptografada
- Token JWT com tempo de expiração
- E-mail único por usuário

---


## 3.3 Diagrama de Classes

O diagrama de classes representa a estrutura estática do sistema, apresentando as entidades do domínio, seus atributos, relacionamentos e multiplicidades.

**Descrição do Diagrama:**

O sistema é composto por seis entidades principais:

- **Banco**: Representa instituições bancárias
- **Conta**: Representa contas bancárias vinculadas a bancos
- **Pessoa**: Representa pessoas físicas ou jurídicas
- **Lancamento**: Representa movimentações financeiras
- **Orcamento**: Representa metas orçamentárias
- **Extrato**: Representa relatórios financeiros gerados

**Relacionamentos:**

- Um Banco pode ter várias Contas (1..*)
- Uma Conta pertence a um Banco (*..1)
- Uma Conta pode ter vários Lancamentos (1..*)
- Um Lancamento pertence a uma Conta (*..1)
- Uma Pessoa pode ter vários Lancamentos (1..*)
- Um Lancamento pertence a uma Pessoa (*..1)
- Orcamento e Extrato são entidades independentes

> **![Figura 2 - Diagrama de Classes](docs/imagens/diagrama_classes_1764974537074.png)**
> Arquivo: diagrama_classes_1764974537074.png

**Figura 2 - Diagrama de Classes**

---

## 3.4 Dicionário de Classes

Esta seção apresenta a descrição detalhada de cada classe do sistema, incluindo responsabilidades, atributos e métodos principais.

### 3.4.1 Entidades do Domínio

#### Classe: Banco

**Descrição:** Representa uma instituição bancária onde contas podem ser criadas.

**Responsabilidades:**
- Armazenar informações da instituição bancária
- Manter relação com contas vinculadas

**Atributos:**

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| id | Long | Identificador único (chave primária) |
| nome | String | Nome da instituição bancária |
| codigo | String | Código único do banco (ex: 001, 237) |

**Relacionamentos:**
- contas: List<Conta> - Lista de contas vinculadas ao banco (OneToMany)

**Restrições:**
- 
ome: NOT NULL
- codigo: NOT NULL, UNIQUE
- Não pode ser excluído se possuir contas vinculadas

---

#### Classe: Conta

**Descrição:** Representa uma conta bancária onde lançamentos financeiros são registrados.

**Responsabilidades:**
- Armazenar dados da conta bancária
- Manter saldo atualizado
- Registrar lançamentos associados

**Atributos:**

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| id | Long | Identificador único |
| descricao | String | Descrição/nome da conta |
| numeroConta | String | Número da conta bancária |
| saldo | BigDecimal | Saldo atual da conta |

**Relacionamentos:**
- anco: Banco - Banco ao qual a conta pertence (ManyToOne)
- lancamentos: List<Lancamento> - Lançamentos da conta (OneToMany)

**Restrições:**
- Todos os atributos são NOT NULL
- anco_id: FK para bancos com ON DELETE RESTRICT
- Não pode serexcluída se possuir lançamentos

---

#### Classe: Pessoa

**Descrição:** Representa uma pessoa física ou jurídica envolvida em transações financeiras.

**Responsabilidades:**
- Armazenar dados de pessoas (PF/PJ)
- Vincular a lançamentos financeiros

**Atributos:**

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| id | Long | Identificador único |
| nome | String | Nome da pessoa |
| documento | String | CPF (PF) ou CNPJ (PJ) |
| tipo | String | Tipo: "PF" ou "PJ" |

**Relacionamentos:**
- lancamentos: List<Lancamento> - Lançamentos associados (OneToMany)

**Restrições:**
- Todos os atributos são NOT NULL
- documento: UNIQUE
- 	ipo: Apenas "PF" ou "PJ"
- Não pode ser excluída com lançamentos vinculados

---

#### Classe: Lancamento

**Descrição:** Representa uma movimentação financeira (receita ou despesa) em uma conta.

**Responsabilidades:**
- Registrar movimentações financeiras
- Atualizar saldo da conta automaticamente
- Vincular transações a contas e pessoas

**Atributos:**

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| id | Long | Identificador único |
| descricao | String | Descrição da movimentação |
| valor | BigDecimal | Valor da movimentação (sempre positivo) |
| dataLancamento | LocalDate | Data da transação |
| tipo | String | Tipo: "RECEITA" ou "DESPESA" |

**Relacionamentos:**
- conta: Conta - Conta onde o lançamento foi registrado (ManyToOne)
- pessoa: Pessoa - Pessoa envolvida na transação (ManyToOne)

**Restrições:**
- Todos os atributos são NOT NULL
- 	ipo: Apenas "RECEITA" ou "DESPESA"
- alor: Sempre positivo
- conta_id: FK com ON DELETE RESTRICT
- pessoa_id: FK com ON DELETE RESTRICT

**Regras Especiais:**
- Ao criar: saldo da conta é atualizado (+RECEITA ou -DESPESA)
- Ao atualizar: saldo anterior é revertido, novo aplicado
- Ao excluir: saldo é revertido

---

#### Classe: Orcamento

**Descrição:** Representa uma meta orçamentária por categoria em um período específico.

**Responsabilidades:**
- Definir limites de gastos por categoria
- Controlar períodos de validade

**Atributos:**

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| id | Long | Identificador único |
| categoria | String | Categoria do orçamento |
| valorLimite | BigDecimal | Valor máximo planejado |
| dataInicio | LocalDate | Início do período |
| dataFim | LocalDate | Fim do período |

**Restrições:**
- Todos os atributos são NOT NULL
- alorLimite: Deve ser positivo
- dataFim >= dataInicio

---

#### Classe: Extrato

**Descrição:** Representa um relatório financeiro gerado para um período específico.

**Responsabilidades:**
- Armazenar histórico de extratos gerados
- Consolidar totais de receitas e despesas
- Calcular saldo do período

**Atributos:**

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| id | Long | Identificador único |
| dataGeracao | LocalDate | Data em que o extrato foi gerado |
| periodoInicio | LocalDate | Início do período analisado |
| periodoFim | LocalDate | Fim do período analisado |
| totalReceitas | BigDecimal | Soma de todas as receitas |
| totalDespesas | BigDecimal | Soma de todas as despesas |
| saldoFinal | BigDecimal | Receitas - Despesas |

**Restrições:**
- Todos os atributos são NOT NULL
- periodoFim >= periodoInicio

---

### 3.4.2 Camada de Controle (Controllers)

Os controllers implementam endpoints REST e delegam operações aos services.

**Quadro 3 - Controllers do sistema**

| Controller | Endpoint Base | Descrição |
|------------|---------------|-----------|
| BancoController | /api/bancos | CRUD de bancos |
| ContaController | /api/contas | CRUD de contas |
| PessoaController | /api/pessoas | CRUD de pessoas |
| LancamentoController | /api/lancamentos | CRUD de lançamentos |
| OrcamentoController | /api/orcamentos | CRUD de orçamentos |
| ExtratoController | /api/extratos | Geração de extratos |

**Métodos padrão por controller:**
- indAll(): GET / - Lista todos
- indById(id): GET /{id} - Busca por ID
- create(dto): POST / - Cria novo registro
- update(id, dto): PUT /{id} - Atualiza registro
- delete(id): DELETE /{id} - Remove registro

**Exceção:** ExtratoController possui apenas:
- gerarExtrato(dto): POST /gerar - Gera extrato

---

### 3.4.3 Camada de Serviço (Services)

Os services contêm a lógica de negócio e coordenam operações entre repositories.

#### BancoService

**Responsabilidades:**
- Validar unicidade de código
- Executar operações CRUD
- Converter entidades em DTOs

**Métodos principais:**
- indAll(): Lista todos os bancos
- indById(Long id): Busca banco por ID
- create(BancoRequestDTO): Cadastra novo banco
- update(Long id, BancoRequestDTO): Atualiza banco
- delete(Long id): Remove banco (se sem contas)

---

#### ContaService

**Responsabilidades:**
- Validar existência de banco
- Gerenciar saldos
- Executar CRUD

**Métodos principais:**
- indAll(): Lista todas as contas
- indById(Long id): Busca conta por ID
- create(ContaRequestDTO): Cadastra nova conta
- update(Long id, ContaRequestDTO): Atualiza conta
- delete(Long id): Remove conta (se sem lançamentos)

---

#### PessoaService

**Responsabilidades:**
- Validar unicidade de documento
- Validar tipo (PF/PJ)
- Executar CRUD

**Métodos principais:**
- indAll(): Lista todas as pessoas
- indById(Long id): Busca pessoa por ID
- create(PessoaRequestDTO): Cadastra nova pessoa
- update(Long id, PessoaRequestDTO): Atualiza pessoa
- delete(Long id): Remove pessoa (se sem lançamentos)

---

#### LancamentoService

**Responsabilidades:**
- **Atualizar saldos automaticamente**
- Validar conta e pessoa
- Gerenciar transações
- Executar CRUD

**Métodos principais:**
- indAll(): Lista todos os lançamentos
- indById(Long id): Busca lançamento por ID
- create(LancamentoRequestDTO): Cadastra novo lançamento e atualiza saldo
- update(Long id, LancamentoRequestDTO): Atualiza lançamento (reverte/aplica saldo)
- delete(Long id): Remove lançamento e reverte saldo
- tualizarSaldo(Conta, valor, tipo, reverter): **Método crítico** que calcula e atualiza saldo

**Lógica de atualização de saldo:**
`
Se tipo == "RECEITA": saldo += valor
Se tipo == "DESPESA": saldo -= valor
Se reverter == true: inverte a operação
`

---

#### OrcamentoService

**Responsabilidades:**
- Validar períodos e valores
- Executar CRUD

**Métodos principais:**
- indAll(): Lista todos os orçamentos
- indById(Long id): Busca orçamento por ID
- create(OrcamentoRequestDTO): Cadastra novo orçamento
- update(Long id, OrcamentoRequestDTO): Atualiza orçamento
- delete(Long id): Remove orçamento

---

#### ExtratoService

**Responsabilidades:**
- Buscar lançamentos por período
- Calcular totais (receitas, despesas, saldo)
- Persistir registro do extrato

**Métodos principais:**
- gerarExtrato(ExtratoRequestDTO): Gera extrato completo

**Lógica de geração:**
1. Busca lançamentos no período (dataLancamentoBetween)
2. Filtra por conta se especificada
3. Soma receitas
4. Soma despesas
5. Calcula saldo final (receitas - despesas)
6. Persiste registro do extrato
7. Retorna DTO com totais e lista de lançamentos

---

### 3.4.4 Camada de Persistência (Repositories)

Interfaces que estendem JpaRepository para acesso aos dados.

**Quadro 4 - Repositories do sistema**

| Repository | Herda de | Métodos adicionais |
|------------|----------|-------------------|
| BancoRepository | JpaRepository<Banco, Long> | (métodos padrão do JPA) |
| ContaRepository | JpaRepository<Conta, Long> | (métodos padrão do JPA) |
| PessoaRepository | JpaRepository<Pessoa, Long> | (métodos padrão do JPA) |
| LancamentoRepository | JpaRepository<Lancamento, Long> | indByDataLancamentoBetween(inicio, fim) |
| OrcamentoRepository | JpaRepository<Orcamento, Long> | (métodos padrão do JPA) |
| ExtratoRepository | JpaRepository<Extrato, Long> | (métodos padrão do JPA) |

---

### 3.4.5 Data Transfer Objects (DTOs)

DTOs são utilizados para transporte de dados entre frontend e backend, evitando exposição direta das entidades.

**Padrão:** Cada entidade possui RequestDTO (entrada) e ResponseDTO (saída)

**Quadro 5 - DTOs do sistema**

| DTO | Tipo | Campos |
|-----|------|--------|
| BancoRequestDTO | Request | nome, codigo |
| BancoResponseDTO | Response | id, nome, codigo |
| ContaRequestDTO | Request | descricao, numeroConta, saldo, bancoId |
| ContaResponseDTO | Response | id, descricao, numeroConta, saldo, nomeBanco |
| PessoaRequestDTO | Request | nome, documento, tipo |
| PessoaResponseDTO | Response | id, nome, documento, tipo |
| LancamentoRequestDTO | Request | descricao, valor, dataLancamento, tipo, contaId, pessoaId |
| LancamentoResponseDTO | Response | id, descricao, valor, dataLancamento, tipo, nomeConta, nomePessoa |
| OrcamentoRequestDTO | Request | categoria, valorLimite, dataInicio, dataFim |
| OrcamentoResponseDTO | Response | id, categoria, valorLimite, dataInicio, dataFim |
| ExtratoRequestDTO | Request | contaId (opcional), periodoInicio, periodoFim |
| ExtratoResponseDTO | Response | id, dataGeracao, periodoInicio, periodoFim, totalReceitas, totalDespesas, saldoFinal, lancamentos[] |

---


## 3.5 Diagramas de Sequência

Os diagramas de sequência ilustram a interação temporal entre os componentes do sistema durante a execução de casos de uso específicos.

### 3.5.1 Sequência: Autenticação JWT

Este diagrama mostra o fluxo completo de autenticação de um usuário no sistema.

**Participantes:**
- Usuario (Ator)
- Frontend (React SPA)
- API Controller
- AuthService
- JwtUtil
- Database

**Fluxo:**
1. Usuário digita credenciais no formulário
2. Frontend envia POST /api/auth/login
3. Controller delega para AuthService
4. AuthService busca usuário no banco
5. AuthService valida senha criptografada
6. AuthService solicita geração de token ao JwtUtil
7. JwtUtil gera e retorna token JWT
8. AuthService retorna token ao Controller
9. Controller responde 200 OK com token
10. Frontend armazena token no localStorage
11. Usuário é redirecionado para dashboard

> **![Figura 3 - Diagrama de Sequência: Autenticação](docs/imagens/diagrama_sequencia_autenticacao_1764974553693.png)**
> Arquivo: diagrama_sequencia_autenticacao_1764974553693.png

**Figura 3 - Diagrama de Sequência: Autenticação**

---

### 3.5.2 Sequência: Criação de Lançamento

Demonstra o fluxo transacional de criação de lançamento com atualização automática de saldo.

**Descrição textual do fluxo:**

`
Usuario -> Frontend: Preencher formulário (descrição, valor, tipo, conta, pessoa)
Frontend -> LancamentoController: POST /api/lancamentos {dto}
LancamentoController -> LancamentoService: create(dto)
LancamentoService -> ContaRepository: findById(contaId)
ContaRepository --> LancamentoService: Conta encontrada
LancamentoService -> PessoaRepository: findById(pessoaId)
PessoaRepository --> LancamentoService: Pessoa encontrada
LancamentoService -> LancamentoService: Iniciar transação @Transactional
LancamentoService -> LancamentoRepository: save(lancamento)
LancamentoRepository --> LancamentoService: Lançamento persistido
LancamentoService -> LancamentoService: atualizarSaldo(conta, valor, tipo, false)
LancamentoService -> ContaRepository: save(conta com novo saldo)
ContaRepository --> LancamentoService: Conta atualizada
LancamentoService -> LancamentoService: Commit da transação
LancamentoService --> LancamentoController: LancamentoResponseDTO
LancamentoController --> Frontend: 201 CREATED {dto}
Frontend --> Usuario: Exibir mensagem de sucesso + atualizar lista
`

> **![Figura 4 - Diagrama de Sequência: Criação de Lançamento](docs/imagens/diagrama_sequencia_lancamento_1764976722737.png)**

**Figura 4 - Diagrama de Sequência: Criação de Lançamento**

**Observação:** Em caso de erro em qualquer ponto após iniciar a transação, ocorre rollback automático e nenhuma alteração é persistida.

---

### 3.5.3 Sequência: Geração de Extrato

Mostra o processo de geração de relatório financeiro.

**Descrição textual do fluxo:**

`
Usuario -> Frontend: Selecionar conta e período
Frontend -> ExtratoController: POST /api/extratos/gerar {conta, inicio, fim}
ExtratoController -> ExtratoService: gerarExtrato(dto)
ExtratoService -> LancamentoRepository: findByDataLancamentoBetween(inicio, fim)
LancamentoRepository --> ExtratoService: Lista de lançamentos
ExtratoService -> ExtratoService: Filtrar por conta (se especificada)
ExtratoService -> ExtratoService: Calcular totalReceitas
ExtratoService -> ExtratoService: Calcular totalDespesas  
ExtratoService -> ExtratoService: Calcular saldoFinal
ExtratoService -> ExtratoRepository: save(extrato)
ExtratoRepository --> ExtratoService: Extrato persistido
ExtratoService -> ExtratoService: Montar DTO com lançamentos
ExtratoService --> ExtratoController: ExtratoResponseDTO
ExtratoController --> Frontend: 200 OK {extrato}
Frontend --> Usuario: Exibir relatório formatado
`

> **[INSERIR FIGURA 5 - Diagrama de Sequência: Geração de Extrato]**

**Figura 5 - Diagrama de Sequência: Geração de Extrato**

---

## 3.6 Diagramas de Atividades

Os diagramas de atividades representam o fluxo de trabalho de processos do sistema.

### 3.6.1 Atividade: Lançamento Financeiro

**Descrição textual do fluxo:**

`
[Início]
  |
  v
[Usuário acessa página de Lançamentos]
  |
  v
[Sistema carrega contas e pessoas]
  |
  v
[Usuário clica "Novo Lançamento"]
  |
  v
[Sistema exibe formulário]
  |
  v
[Usuário preenche dados]
  |
  v
<Dados válidos?> --[Não]--> [Exibir erros de validação] --> [Retorna ao formulário]
  |
  [Sim]
  v
[Enviar requisição POST]
  |
  v
<Conta existe?> --[Não]--> [Retornar erro 404] --> [Fim]
  |
  [Sim]
  v
<Pessoa existe?> --[Não]--> [Retornar erro 404] --> [Fim]
  |
  [Sim]
  v
[Iniciar transação]
  |
  v
[Persistir lançamento]
  |
  v
<Tipo é RECEITA?> --[Sim]--> [Incrementar saldo da conta]
  |                        |
  [Não]                    v
  |                   [Salvar conta atualizada]
  v                        |
[Decrementar saldo]        |
  |                        |
  v                        |
[Salvar conta] ------------+
  |
  v
[Commit transação]
  |
  v
[Retornar sucesso]
  |
  v
[Atualizar interface]
  |
  v
[Fim]
`

> **[INSERIR FIGURA 6 - Diagrama de Atividades: Lançamento Financeiro]**

**Figura 6 - Diagrama de Atividades: Lançamento Financeiro**

---

### 3.6.2 Atividade: Autenticação de Usuário

**Descrição textual do fluxo:**

`
[Início]
  |
  v
[Usuário acessa /login]
  |
  v
[Sistema exibe formulário]
  |
  v
[Usuário preenche email e senha]
  |
  v
[Usuário clica "Entrar"]
  |
  v
<Campos preenchidos?> --[Não]--> [Exibir erro de validação] --> [Retornar ao formulário]
  |
  [Sim]
  v
[Enviar POST /api/auth/login]
  |
  v
[Backend busca usuário por email]
  |
  v
<Usuário encontrado?> --[Não]--> [Retornar 401 Unauthorized]
  |                                      |
  [Sim]                                 v
  |                            [Exibir "Credenciais inválidas"]
  v                                      |
[Validar senha criptografada]           |
  |                                      |
  v                                      |
<Senha válida?> --[Não]------------------+
  |
  [Sim]
  v
[Gerar token JWT]
  |
  v
[Retornar 200 OK com token]
  |
  v
[Frontend armazena token no localStorage]
  |
  v
[Redirecionar para /dashboard]
  |
  v
[Fim]
`

> **[INSERIR FIGURA 7 - Diagrama de Atividades: Autenticação]**

**Figura 7 - Diagrama de Atividades: Autenticação**

---

## 3.7 Diagrama de Máquina de Estados

Os diagramas de máquina de estados modelam os diferentes estados pelos quais um objeto pode passar durante seu ciclo de vida.

### 3.7.1 Estados: Lançamento

**Descrição textual dos estados:**

`
[Novo] 
  |
  | (Usuário preenche formulário)
  v
[Em Validação]
  |
  | (Dados válidos)
  v
[Pendente Persistência]
  |
  | (Transação iniciada)
  v
[Persistido]
  |
  | (Saldo atualizado)
  v
[Ativo]
  |
  +---(Usuário edita)----> [Em Edição]
  |                             |
  |                             | (Saldo revertido)
  |                             v
  |                        [Atualizando]
  |                             |
  |                             | (Novo saldo aplicado)
  |                             v
  +-----------------------------+[Ativo]
  |
  | (Usuário solicita exclusão)
  v
[Aguardando Confirmação]
  |
  | (Confirmado)
  v
[Excluindo]
  |
  | (Saldo revertido)
  v
[Excluído]
`

**Estados possíveis:**
- **Novo**: Lançamento sendo criado no formulário
- **Em Validação**: Dados sendo validados
- **Pendente Persistência**: Aguardando gravação no banco
- **Persistido**: Salvo mas saldo ainda não atualizado
- **Ativo**: Lançamento ativo no sistema
- **Em Edição**: Sendo alterado
- **Atualizando**: Aplicando mudanças
- **Aguardando Confirmação**: Exclusão solicitada
- **Excluindo**: Processo de exclusão em andamento
- **Excluído**: Removido do sistema

> **[INSERIR FIGURA 8 - Diagrama de Estados: Lançamento]**

**Figura 8 - Diagrama de Estados: Lançamento**

---

### 3.7.2 Estados: Orçamento

**Descrição textual dos estados:**

`
[Novo]
  |
  | (Criação)
  v
[Aguardando Início]
  |
  | (dataInicio alcançada)
  v
[Ativo]
  |
  +---(dataFim alcançada)----> [Expirado]
  |
  +---(Usuário edita)---------> [Em Edição]
  |                                  |
  |                                  v
  +----------------------------------+[Ativo]
  |
  | (Usuário exclui)
  v
[Excluído]
`

**Estados possíveis:**
- **Novo**: Orçamento sendo cadastrado
- **Aguardando Início**: Cadastrado mas período ainda não iniciou
- **Ativo**: Período vigente
- **Em Edição**: Sendo modificado
- **Expirado**: Período encerrado (dataFim ultrapassada)
- **Excluído**: Removido do sistema

> **[INSERIR FIGURA 9 - Diagrama de Estados: Orçamento]**

**Figura 9 - Diagrama de Estados: Orçamento**

---


# 4. EXPERIÊNCIA DO USUÁRIO (UX)

## 4.1 Personas

As personas representam perfis típicos de usuários do sistema MeuControle, auxiliando no entendimento das necessidades e objetivos dos diferentes públicos-alvo.

### Persona 1: Maria Silva - Profissional Autônoma

**Dados Demográficos:**
- Idade: 32 anos
- Profissão: Designer Gráfica Freelancer
- Escolaridade: Superior Completo
- Renda: Variável (R\$ 3.000 - R\$ 7.000/mês)

**Perfil:**
Maria trabalha como freelancer e precisa controlar múltiplas fontes de receita de diferentes clientes. Ela possui duas contas bancárias: uma pessoal e outra profissional. Tem dificuldade em separar despesas pessoais de profissionais e precisa gerar relatórios mensais para planejamento tributário.

**Objetivos:**
- Controlar receitas de diferentes clientes
- Separar despesas pessoais de profissionais
- Planejar orçamento mensal
- Gerar extratos para prestação de contas

**Frustrações:**
- Dificuldade em visualizar saúde financeira geral
- Tempo gasto com planilhas manuais
- Esquecimento de lançar pequenas despesas

**Comportamento Digital:**
- Utiliza smartphone e computador diariamente
- Familiarizada com aplicativos financeiros
- Prefere interfaces visuais e gráficas

---

### Persona 2: João Santos - Funcionário CLT

**Dados Demográficos:**
- Idade: 28 anos
- Profissão: Analista de Sistemas
- Escolaridade: Superior Completo
- Renda: R\$ 5.500/mês (fixa)

**Perfil:**
João tem renda fixa mensal e busca economizar para objetivos de médio prazo (viagem, compra de carro). Possui uma conta corrente e uma poupança. Quer controlar gastos para não ultrapassar o orçamento mensal e identificar onde pode economizar.

**Objetivos:**
- Registrar todas as despesas mensais
- Estabelecer limites por categoria (alimentação, lazer, transporte)
- Acompanhar evolução de economia
- Visualizar gráficos de gastos

**Frustrações:**
- Gastar mais do que planejado em categorias específicas
- Não ter visibilidade de para onde vai o dinheiro
- Dificuldade em manter disciplina financeira

**Comportamento Digital:**
- Usuário avançado de tecnologia
- Acessa sistemas principalmente via desktop
- Valoriza dashboards e indicadores visuais

---

## 4.2 Cenários de Uso

Os cenários descrevem situações reais de uso do sistema pelas personas.

### Cenário 1: Controle Mensal de Despesas Pessoais

**Persona:** João Santos

**Contexto:** Início do mês, João recebeu seu salário e deseja planejar seus gastos.

**Situação:**
1. João acessa o sistema MeuControle no domingo à noite
2. Visualiza o dashboard com o saldo atual de suas contas
3. Acessa "Orçamentos" e define limites para o mês:
   - Alimentação: R\$ 800
   - Transporte: R\$ 400
   - Lazer: R\$ 600
   - Outros: R\$ 500
4. Durante o mês, sempre que faz uma compra, registra imediatamente no app
5. Ao final do mês, gera um extrato para analisar se cumpriu o orçamento

**Resultado Esperado:**
- João consegue visualizar em tempo real quanto já gastou em cada categoria
- Recebe feedback visual de aproximação dos limites
- Ao final do mês, identifica que gastou 30% a mais em lazer e decide ajustar para o próximo mês

---

### Cenário 2: Separação de Receitas Profissionais

**Persona:** Maria Silva

**Contexto:** Maria precisa separar receitas de clientes PF e PJ para fins fiscais.

**Situação:**
1. Maria cadastra seus clientes no módulo "Pessoas":
   - Cliente A (PJ - CNPJ)
   - Cliente B (PF - CPF)
   - Cliente C (PJ - CNPJ)
2. Cadastra duas contas: "Conta Profissional" e "Conta Pessoal"
3. Ao receber pagamento do Cliente A, registra:
   - Lançamento tipo RECEITA
   - Valor: R\$ 2.500
   - Conta: Profissional
   - Pessoa: Cliente A
4. Repete o processo para cada recebimento
5. Ao final do trimestre, gera extrato da "Conta Profissional"

**Resultado Esperado:**
- Maria visualiza todas as receitas de clientes PJ separadamente
- Consegue gerar relatório para contador
- Identifica quais clientes são mais rentáveis

---

### Cenário 3: Análise de Saúde Financeira

**Persona:** Ambas

**Contexto:** Usuário deseja entender sua situação financeira geral.

**Situação:**
1. Usuário acessa o Dashboard
2. Visualiza três indicadores principais:
   - Saldo Total: R\$ 8.450,00 (soma de todas as contas)
   - Receitas do Mês: R\$ 5.500,00
   - Despesas do Mês: R\$ 3.200,00
3. Observa gráfico de receitas vs despesas dos últimos 6 meses
4. Analisa tabela de lançamentos recentes
5. Identifica padrões de gastos

**Resultado Esperado:**
- Visão consolidada da situação financeira
- Identificação rápida de tendências
- Tomada de decisão informada sobre planejamento futuro

---

## 4.3 Navegação

### 4.3.1 Estrutura de Navegação

O sistema possui navegação lateral fixa (Sidebar) com os seguintes itens:

`
MeuControle
+-- Dashboard (Painel Inicial)
+-- Cadastros
¦   +-- Bancos
¦   +-- Contas
¦   +-- Pessoas
+-- Movimentações
¦   +-- Lançamentos
¦   +-- Extratos
+-- Planejamento
¦   +-- Orçamentos
+-- Configurações
    +-- Sair
`

### 4.3.2 Fluxos de Navegação Principais

**Fluxo 1: Cadastro Completo de Lançamento**
`
Login ? Dashboard ? Lançamentos ? Novo Lançamento ? 
[Formulário] ? Salvar ? Lista de Lançamentos Atualizada
`

**Fluxo 2: Geração de Extrato**
`
Login ? Dashboard ? Extratos ? 
Selecionar Conta e Período ? Gerar ? 
Visualizar Relatório ? (Opcional) Exportar PDF
`

**Fluxo 3: Configuração Inicial do Sistema**
`
Login ? Bancos ? Cadastrar Banco1 ? 
Contas ? Cadastrar Conta1 ? 
Pessoas ? Cadastrar Pessoa1 ? 
Lançamentos ? Registrar Primeiro Lançamento
`

### 4.3.3 Mapa de Navegação

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

**Figura 10 - Mapa de Navegação**

---

## 4.4 Wireframes

### 4.4.1 Tela de Login

**Elementos:**
- Logo do sistema centralizado
- Campo: E-mail (input type="email")
- Campo: Senha (input type="password")
- Botão: "Entrar" (primário, azul)
- Link: "Criar nova conta"
- Layout minimalista e limpo

**Comportamento:**
- Validação em tempo real dos campos
- Exibição de erros abaixo de cada campo
- Feedback visual ao clicar em "Entrar" (loading)

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

---

### 4.4.2 Dashboard

**Layout:**
- Header superior: Logo, título da página, botão Sair
- Sidebar esquerda: Menu de navegação
- Área principal:
  - Seção 1: Três cards KPI (Saldo Total, Receitas, Despesas)
  - Seção 2: Grid 2 colunas
    - Coluna 1: Gráfico de barras (Receitas x Despesas)
    - Coluna 2: Tabela de lançamentos recentes

**Características Visuais:**
- Cards com ícones coloridos
- Gráficos responsivos (Recharts)
- Paleta profissional (azul, verde, vermelho)

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

---

### 4.4.3 Listagem (Exemplo: Bancos)

**Elementos:**
- Header com título "Bancos" e botão "+ Novo Banco"
- Tabela com colunas: ID, Nome, Código, Ações
- Cada linha possui botões: Editar (ícone lápis), Excluir (ícone lixeira)
- Paginação (se necessário)

**Comportamento:**
- Hover em linhas muda background
- Clique em Editar abre formulário
- Clique em Excluir solicita confirmação

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

---

### 4.4.4 Formulário de Cadastro/Edição

**Estrutura:**
- Card branco centralizado
- Título: "Novo Banco" ou "Editar Banco"
- Campos do formulário (verticais):
  - Nome do Banco (input text)
  - Código do Banco (input text)
- Botões na parte inferior:
  - "Cancelar" (secundário, cinza) - retorna à listagem
  - "Salvar" (primário, azul) - submete formulário

**Validações:**
- Campos obrigatórios marcados com asterisco
- Mensagens de erro em vermelho abaixo de cada campo

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

---

### 4.4.5 Tela de Lançamentos

**Características Específicas:**
- Filtros superiores: Conta, Período, Tipo
- Botão "+ Novo Lançamento" destacado
- Tabela com colunas: Data, Descrição, Tipo, Conta, Pessoa, Valor, Ações
- Valores de RECEITA em verde, DESPESA em vermelho
- Total acumulado no rodapé da tabela

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

---

### 4.4.6 Tela de Extratos

**Layout:**
- Seção superior: Filtros
  - Select: Conta (opcional - "Todas as contas")
  - Date Picker: Data Início
  - Date Picker: Data Fim
  - Botão: "Gerar Extrato"
- Seção de resultados (após gerar):
  - Cabeçalho: Período e Conta
  - Cards: Total Receitas, Total Despesas, Saldo do Período
  - Tabela detalhada de lançamentos
  - Botão: "Exportar PDF"

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

---

## 4.5 Protótipos

### 4.5.1 Sistema de Design

**Paleta de Cores:**
`
Primária (Azul):   #3B82F6
Sucesso (Verde):   #10B981
Erro (Vermelho):   #EF4444
Neutros:
  - Background: #F9FAFB
  - Texto Título: #1F2937
  - Texto Corpo: #6B7280
  - Bordas: #E5E7EB
`

**Tipografia:**
- Família: System fonts (sans-serif)
- Tamanhos:
  - H1: 2rem (32px)
  - H2: 1.5rem (24px)
  - Body: 1rem (16px)
  - Small: 0.875rem (14px)

**Espaçamento:**
- Unidade base: 0.5rem (8px)
- Múltiplos: 1rem, 1.5rem, 2rem, 3rem

---

### 4.5.2 Componentes Reutilizáveis

#### Componente: Card

**Propriedades:**
- Background: Branco
- Border Radius: 12px
- Box Shadow: Sutil
- Padding: 2rem

**Uso:** Containers principais para seções

---

#### Componente: Button

**Variantes:**
- **Primary**: Background azul, texto branco
- **Secondary**: Background cinza claro, texto escuro
- **Danger**: Background vermelho, texto branco

**Estados:**
- Default
- Hover (background mais escuro)
- Active (scale 0.98)
- Disabled (opacidade 50%)

---

#### Componente: Input

**Propriedades:**
- Border: 1px solid #E5E7EB
- Border Radius: 8px
- Padding: 0.75rem
- Focus: Border azul, box-shadow

**Variantes:**
- Text
- Number
- Date
- Select

---

#### Componente: Table

**Estrutura:**
- Header: Background cinza claro, texto em negrito
- Rows: Alternância sutil de background (zebra)
- Hover em rows: Background azul muito claro
- Bordas: Apenas horizontais

---

#### Componente: Modal

**Estrutura:**
- Overlay: Background preto com 50% opacidade
- Container: Card centralizado
- Header: Título e botão fechar (X)
- Body: Conteúdo do modal
- Footer: Botões de ação

**Uso:** Confirmações, formulários rápidos

---

### 4.5.3 Responsividade

**Breakpoints:**
`
Mobile:  < 768px
Tablet:  768px - 1024px
Desktop: > 1024px
`

**Adaptações:**
- Mobile: Menu lateral vira drawer/hamburger
- Tablet: Grids de 2 colunas viram 1 coluna
- Desktop: Layout completo com sidebar fixa

---

### 4.5.4 Estados de Interface

**Loading:**
- Spinner centralizado durante carregamento de dados
- Skeleton screens em cards (opcional)

**Empty State:**
- Ícone ilustrativo
- Mensagem: "Nenhum registro encontrado"
- Botão de ação primária (ex: "+ Adicionar primeiro banco")

**Error State:**
- Ícone de erro
- Mensagem descritiva do problema
- Botão "Tentar novamente"

---


# 5. BANCO DE DADOS

## 5.1 Modelo Entidade-Relacionamento (MER)

O Modelo Entidade-Relacionamento representa a estrutura conceitual do banco de dados do sistema MeuControle.

### 5.1.1 Entidades

O sistema possui seis entidades principais:

1. **BANCO**: Instituições bancárias
2. **CONTA**: Contas banc árias dos usuários
3. **PESSOA**: Pessoas físicas ou jurídicas
4. **LANCAMENTO**: Movimentações financeiras
5. **ORCAMENTO**: Metas orçamentárias
6. **EXTRATO**: Relatórios financeiros gerados

### 5.1.2 Relacionamentos

**Quadro 6 - Relacionamentos do MER**

| Relacionamento | Cardinalidade | Descrição |
|----------------|---------------|-----------|
| BANCO possui CONTA | 1:N | Um banco pode ter várias contas |
| CONTA pertence a BANCO | N:1 | Cada conta pertence a um banco |
| CONTA possui LANCAMENTO | 1:N | Uma conta pode ter vários lançamentos |
| LANCAMENTO pertence a CONTA | N:1 | Cada lançamento pertence a uma conta |
| PESSOA possui LANCAMENTO | 1:N | Uma pessoa pode ter vários lançamentos |
| LANCAMENTO pertence a PESSOA | N:1 | Cada lançamento pertence a uma pessoa |

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

**Figura 17 - Modelo Entidade-Relacionamento**

**Observação:** As entidades ORCAMENTO e EXTRATO são independentes, não possuindo relacionamentos com outras entidades no modelo atual.

---

## 5.2 Modelo Lógico

O modelo lógico apresenta o esquema relacional derivado do MER, incluindo chaves primárias, chaves estrangeiras e tipos de dados.

### 5.2.1 Esquema Relacional

`sql
BANCOS(
  id: BIGINT [PK],
  nome: VARCHAR(255) [NOT NULL],
  codigo: VARCHAR(255) [NOT NULL] [UNIQUE]
)

CONTAS(
  id: BIGINT [PK],
  descricao: VARCHAR(255) [NOT NULL],
  numero_conta: VARCHAR(255) [NOT NULL],
  saldo: DECIMAL(19,2) [NOT NULL],
  banco_id: BIGINT [FK -> BANCOS.id] [NOT NULL] [ON DELETE RESTRICT]
)

PESSOAS(
  id: BIGINT [PK],
  nome: VARCHAR(255) [NOT NULL],
  documento: VARCHAR(255) [NOT NULL] [UNIQUE],
  tipo: VARCHAR(2) [NOT NULL] CHECK(tipo IN ('PF', 'PJ'))
)

LANCAMENTOS(
  id: BIGINT [PK],
  descricao: VARCHAR(255) [NOT NULL],
  valor: DECIMAL(19,2) [NOT NULL],
  data_lancamento: DATE [NOT NULL],
  tipo: VARCHAR(10) [NOT NULL] CHECK(tipo IN ('RECEITA', 'DESPESA')),
  conta_id: BIGINT [FK -> CONTAS.id] [NOT NULL] [ON DELETE RESTRICT],
  pessoa_id: BIGINT [FK -> PESSOAS.id] [NOT NULL] [ON DELETE RESTRICT]
)

ORCAMENTOS(
  id: BIGINT [PK],
  categoria: VARCHAR(255) [NOT NULL],
  valor_limite: DECIMAL(19,2) [NOT NULL],
  data_inicio: DATE [NOT NULL],
  data_fim: DATE [NOT NULL]
)

EXTRATOS(
  id: BIGINT [PK],
  data_geracao: DATE [NOT NULL],
  periodo_inicio: DATE [NOT NULL],
  periodo_fim: DATE [NOT NULL],
  total_receitas: DECIMAL(19,2) [NOT NULL],
  total_despesas: DECIMAL(19,2) [NOT NULL],
  saldo_final: DECIMAL(19,2) [NOT NULL]
)
`

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

**Figura 18 - Modelo Lógico**

---

## 5.3 Descrição das Tabelas

### Tabela: bancos

**Descrição:** Armazena informações das instituições bancárias.

**Quadro 7 - Estrutura da tabela bancos**

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Identificador único |
| nome | VARCHAR(255) | NOT NULL | Nome da instituição bancária |
| codigo | VARCHAR(255) | NOT NULL, UNIQUE | Código único do banco |

**Índices:**
- PK_bancos: PRIMARY KEY (id)
- UK_bancos_codigo: UNIQUE (codigo)

---

### Tabela: contas

**Descrição:** Armazena contas bancárias vinculadas a bancos.

**Quadro 8 - Estrutura da tabela contas**

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Identificador único |
| descricao | VARCHAR(255) | NOT NULL | Descrição da conta |
| numero_conta | VARCHAR(255) | NOT NULL | Número da conta bancária |
| saldo | DECIMAL(19,2) | NOT NULL | Saldo atual da conta |
| banco_id | BIGINT | NOT NULL, FK | Referência ao banco |

**Índices:**
- PK_contas: PRIMARY KEY (id)
- FK_contas_banco: FOREIGN KEY (banco_id) REFERENCES bancos(id) ON DELETE RESTRICT

---

### Tabela: pessoas

**Descrição:** Armazena pessoas físicas e jurídicas.

**Quadro 9 - Estrutura da tabela pessoas**

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Identificador único |
| nome | VARCHAR(255) | NOT NULL | Nome da pessoa |
| documento | VARCHAR(255) | NOT NULL, UNIQUE | CPF ou CNPJ |
| tipo | VARCHAR(2) | NOT NULL, CHECK | Tipo: 'PF' ou 'PJ' |

**Índices:**
- PK_pessoas: PRIMARY KEY (id)
- UK_pessoas_documento: UNIQUE (documento)

**Constraints:**
- CK_pessoas_tipo: CHECK (tipo IN ('PF', 'PJ'))

---

### Tabela: lancamentos

**Descrição:** Armazena movimentações financeiras (receitas e despesas).

**Quadro 10 - Estrutura da tabela lancamentos**

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Identificador único |
| descricao | VARCHAR(255) | NOT NULL | Descrição da movimentação |
| valor | DECIMAL(19,2) | NOT NULL | Valor da movimentação |
| data_lancamento | DATE | NOT NULL | Data da transação |
| tipo | VARCHAR(10) | NOT NULL, CHECK | 'RECEITA' ou 'DESPESA' |
| conta_id | BIGINT | NOT NULL, FK | Referência à conta |
| pessoa_id | BIGINT | NOT NULL, FK | Referência à pessoa |

**Índices:**
- PK_lancamentos: PRIMARY KEY (id)
- FK_lancamentos_conta: FOREIGN KEY (conta_id) REFERENCES contas(id) ON DELETE RESTRICT
- FK_lancamentos_pessoa: FOREIGN KEY (pessoa_id) REFERENCES pessoas(id) ON DELETE RESTRICT
- IDX_lancamentos_data: INDEX (data_lancamento) - Para otimizar consultas por período

**Constraints:**
- CK_lancamentos_tipo: CHECK (tipo IN ('RECEITA', 'DESPESA'))

---

### Tabela: orcamentos

**Descrição:** Armazena metas orçamentárias por categoria.

**Quadro 11 - Estrutura da tabela orcamentos**

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Identificador único |
| categoria | VARCHAR(255) | NOT NULL | Nome da categoria |
| valor_limite | DECIMAL(19,2) | NOT NULL | Valor máximo planejado |
| data_inicio | DATE | NOT NULL | Início do período |
| data_fim | DATE | NOT NULL | Fim do período |

**Índices:**
- PK_orcamentos: PRIMARY KEY (id)

---

### Tabela: extratos

**Descrição:** Armazena registros históricos de extratos gerados.

**Quadro 12 - Estrutura da tabela extratos**

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Identificador único |
| data_geracao | DATE | NOT NULL | Data de geração do extrato |
| periodo_inicio | DATE | NOT NULL | Início do período analisado |
| periodo_fim | DATE | NOT NULL | Fim do período analisado |
| total_receitas | DECIMAL(19,2) | NOT NULL | Soma de receitas do período |
| total_despesas | DECIMAL(19,2) | NOT NULL | Soma de despesas do período |
| saldo_final | DECIMAL(19,2) | NOT NULL | Saldo do período (receitas - despesas) |

**Índices:**
- PK_extratos: PRIMARY KEY (id)

---

## 5.4 Regras de Integridade

### 5.4.1 Integridade de Domínio

**Regra 1:** Todos os valores monetários (saldo, valor, valor_limite, etc.) devem ser representados como DECIMAL(19,2) para garantir precisão.

**Regra 2:** Campos de tipo enum (tipo de pessoa, tipo de lançamento) devem ser validados através de constraints CHECK.

**Regra 3:** Datas devem ser armazenadas como DATE (sem hora), pois o sistema trabalha com períodos diários.

**Regra 4:** Códigos e documentos únicos devem possuir constraint UNIQUE.

### 5.4.2 Integridade Referencial

**Regra 5:** Todas as chaves estrangeiras utilizam **ON DELETE RESTRICT** para prevenir exclusões em cascata indesejadas.

**Implementação:**
`sql
FK_contas_banco: 
  FOREIGN KEY (banco_id) REFERENCES bancos(id) ON DELETE RESTRICT
  
FK_lancamentos_conta: 
  FOREIGN KEY (conta_id) REFERENCES contas(id) ON DELETE RESTRICT
  
FK_lancamentos_pessoa: 
  FOREIGN KEY (pessoa_id) REFERENCES pessoas(id) ON DELETE RESTRICT
`

**Justificativa:** O sistema exige validação manual antes de exclusões para evitar perda de dados e inconsistências.

### 5.4.3 Integridade de Chave

**Regra 6:** Todas as tabelas possuem chave primária do tipo BIGINT com AUTO_INCREMENT.

**Regra 7:** Valores de chave primária são gerados automaticamente pelo banco de dados (estratégia IDENTITY).

### 5.4.4 Regras de Validação Adicionais

**Regra 8:** O saldo de uma conta deve refletir corretamente a soma dos lançamentos:
`
saldo_conta = saldo_inicial + S(receitas) - S(despesas)
`

**Regra 9:** Datas de período em orçamentos e extratos:
`
data_fim >= data_inicio
`

**Regra 10:** Valores de lançamentos devem ser sempre positivos (a natureza é determinada pelo campo 'tipo').

---

## 5.5 Scripts SQL

### 5.5.1 Scripts DDL (Data Definition Language)

#### Criação da tabela bancos

`sql
CREATE TABLE bancos (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    codigo VARCHAR(255) NOT NULL UNIQUE
);
`

#### Criação da tabela contas

`sql
CREATE TABLE contas (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(255) NOT NULL,
    numero_conta VARCHAR(255) NOT NULL,
    saldo DECIMAL(19,2) NOT NULL,
    banco_id BIGINT NOT NULL,
    CONSTRAINT FK_contas_banco 
        FOREIGN KEY (banco_id) 
        REFERENCES bancos(id) 
        ON DELETE RESTRICT
);
`

#### Criação da tabela pessoas

`sql
CREATE TABLE pessoas (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    documento VARCHAR(255) NOT NULL UNIQUE,
    tipo VARCHAR(2) NOT NULL,
    CONSTRAINT CK_pessoas_tipo 
        CHECK (tipo IN ('PF', 'PJ'))
);
`

#### Criação da tabela lancamentos

`sql
CREATE TABLE lancamentos (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(255) NOT NULL,
    valor DECIMAL(19,2) NOT NULL,
    data_lancamento DATE NOT NULL,
    tipo VARCHAR(10) NOT NULL,
    conta_id BIGINT NOT NULL,
    pessoa_id BIGINT NOT NULL,
    CONSTRAINT CK_lancamentos_tipo 
        CHECK (tipo IN ('RECEITA', 'DESPESA')),
    CONSTRAINT FK_lancamentos_conta 
        FOREIGN KEY (conta_id) 
        REFERENCES contas(id) 
        ON DELETE RESTRICT,
    CONSTRAINT FK_lancamentos_pessoa 
        FOREIGN KEY (pessoa_id) 
        REFERENCES pessoas(id) 
        ON DELETE RESTRICT
);

-- Índice para otimizar consultas por período
CREATE INDEX IDX_lancamentos_data 
    ON lancamentos(data_lancamento);
`

#### Criação da tabela orcamentos

`sql
CREATE TABLE orcamentos (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    categoria VARCHAR(255) NOT NULL,
    valor_limite DECIMAL(19,2) NOT NULL,
    data_inicio DATE NOT NULL,
    data_fim DATE NOT NULL
);
`

#### Criação da tabela extratos

`sql
CREATE TABLE extratos (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    data_geracao DATE NOT NULL,
    periodo_inicio DATE NOT NULL,
    periodo_fim DATE NOT NULL,
    total_receitas DECIMAL(19,2) NOT NULL,
    total_despesas DECIMAL(19,2) NOT NULL,
    saldo_final DECIMAL(19,2) NOT NULL
);
`

### 5.5.2 Scripts DML (Exemplos)

#### Inserção de dados de exemplo

`sql
-- Inserir banco
INSERT INTO bancos (nome, codigo) VALUES ('Banco do Brasil', '001');

-- Inserir conta
INSERT INTO contas (descricao, numero_conta, saldo, banco_id) 
VALUES ('Conta Corrente', '12345-6', 1000.00, 1);

-- Inserir pessoa
INSERT INTO pessoas (nome, documento, tipo) 
VALUES ('João Silva', '123.456.789-00', 'PF');

-- Inserir lançamento (receita)
INSERT INTO lancamentos (descricao, valor, data_lancamento, tipo, conta_id, pessoa_id)
VALUES ('Salário', 5000.00, '2024-12-01', 'RECEITA', 1, 1);

-- Inserir lançamento (despesa)
INSERT INTO lancamentos (descricao, valor, data_lancamento, tipo, conta_id, pessoa_id)
VALUES ('Supermercado', 350.00, '2024-12-02', 'DESPESA', 1, 1);
`

#### Consultas úteis

`sql
-- Saldo total de todas as contas
SELECT SUM(saldo) AS saldo_total FROM contas;

-- Lançamentos de um período
SELECT * FROM lancamentos 
WHERE data_lancamento BETWEEN '2024-12-01' AND '2024-12-31'
ORDER BY data_lancamento DESC;

-- Total de receitas e despesas por conta
SELECT 
    c.descricao AS conta,
    SUM(CASE WHEN l.tipo = 'RECEITA' THEN l.valor ELSE 0 END) AS receitas,
    SUM(CASE WHEN l.tipo = 'DESPESA' THEN l.valor ELSE 0 END) AS despesas
FROM contas c
LEFT JOIN lancamentos l ON l.conta_id = c.id
GROUP BY c.id, c.descricao;

-- Verificar integridade do saldo de uma conta
SELECT 
    c.descricao,
    c.saldo AS saldo_registrado,
    (
        SELECT c2.saldo + 
               COALESCE(SUM(CASE WHEN l.tipo = 'RECEITA' THEN l.valor ELSE -l.valor END), 0)
        FROM contas c2
        LEFT JOIN lancamentos l ON l.conta_id = c2.id
        WHERE c2.id = c.id
    ) AS saldo_calculado
FROM contas c;
`

---

## 5.6 Mapeamento Objeto-Relacional (ORM)

O sistema utiliza JPA (Java Persistence API) com Hibernate como provedor de ORM para mapear objetos Java em tabelas do banco de dados.

### 5.6.1 Configuração JPA

**Arquivo:** pplication.properties (ou similar)

`properties
# Configuração do banco H2 (desenvolvimento)
spring.datasource.url=jdbc:h2:mem:meucontrole
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# JPA/Hibernate
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
`

### 5.6.2 Anotações JPA Utilizadas

**Quadro 13 - Principais anotações JPA**

| Anotação | Descrição | Uso |
|----------|-----------|-----|
| @Entity | Marca classe como entidade JPA | Todas as entidades do domínio |
| @Table | Define nome da tabela | Especificar nome customizado |
| @Id | Marca atributo como chave primária | Atributo 'id' de cada entidade |
| @GeneratedValue | Define estratégia de geração de ID | strategy = IDENTITY |
| @Column | Configura coluna do banco | NOT NULL, UNIQUE, etc. |
| @ManyToOne | Relacionamento muitos-para-um | Conta ? Banco, Lançamento ? Conta |
| @OneToMany | Relacionamento um-para-muitos | Banco ? Contas |
| @JoinColumn | Define coluna de junção (FK) | name, nullable, etc. |

### 5.6.3 Exemplo de Mapeamento - Classe Lancamento

`java
@Entity
@Table(name = "lancamentos")
public class Lancamento {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String descricao;
    
    @Column(nullable = false)
    private BigDecimal valor;
    
    @Column(nullable = false)
    private LocalDate dataLancamento;
    
    @Column(nullable = false)
    private String tipo; // RECEITA ou DESPESA
    
    @ManyToOne(optional = false)
    @JoinColumn(name = "conta_id", nullable = false)
    private Conta conta;
    
    @ManyToOne(optional = false)
    @JoinColumn(name = "pessoa_id", nullable = false)
    private Pessoa pessoa;
    
    // Getters e Setters...
}
`

### 5.6.4 Estratégia de Geração de ID

Todas as entidades utilizam **GenerationType.IDENTITY**:
- O banco de dados gera automaticamente o ID (AUTO_INCREMENT)
- Garante unicidade
- Adequado para bancos relacionais tradicionais

### 5.6.5 Relacionamentos Bidirecionais

**Exemplo: Banco ? Conta**

`java
// Em Banco.java
@OneToMany(mappedBy = "banco")
private List<Conta> contas;

// Em Conta.java
@ManyToOne(optional = false)
@JoinColumn(name = "banco_id", nullable = false)
private Banco banco;
`

**Observação:** O atributo mappedBy indica que a responsabilidade do relacionamento está na classe Conta.

### 5.6.6 Lazy vs Eager Loading

**Configuração padrão:**
- @ManyToOne: EAGER (carrega imediatamente)
- @OneToMany: LAZY (carrega sob demanda)

**Justificativa:** Evita problemas de N+1 queries e melhora performance ao não carregar coleções desnecessariamente.

---


# 6. ARQUITETURA DE SOFTWARE

## 6.1 Visão Geral da Arquitetura

O sistema MeuControle adota uma arquitetura moderna de separação entre frontend e backend, seguindo o padrão de **Arquitetura em Camadas** no backend e **Single Page Application (SPA)** no frontend.

### 6.1.1 Visão de Alto Nível

`
+-------------------------------------+
¦          FRONTEND (React SPA)        ¦
¦  +------------------------------+   ¦
¦  ¦   Componentes de Interface   ¦   ¦
¦  +------------------------------¦   ¦
¦  ¦   Gerenciamento de Estado    ¦   ¦
¦  +------------------------------¦   ¦
¦  ¦   Serviços / API Client      ¦   ¦
¦  +------------------------------+   ¦
+-------------------------------------+
              ¦ HTTP/JSON (REST)
              ¦ JWT Token
              ?
+-------------------------------------+
¦        BACKEND (Spring Boot)         ¦
¦  +------------------------------+   ¦
¦  ¦       Controller Layer       ¦   ¦
¦  ¦     (API REST Endpoints)     ¦   ¦
¦  +------------------------------¦   ¦
¦  ¦       Service Layer          ¦   ¦
¦  ¦   (Lógica de Negócio +       ¦   ¦
¦  ¦    Gerenciamento de Saldo)   ¦   ¦
¦  +------------------------------¦   ¦
¦  ¦     Repository Layer         ¦   ¦
¦  ¦    (Acesso a Dados JPA)      ¦   ¦
¦  +------------------------------+   ¦
+-----------------+-------------------+
                  ¦ JDBC
                  ?
+-------------------------------------+
¦      BANCO DE DADOS (H2/PostgreSQL) ¦
¦         Modelo Relacional            ¦
+-------------------------------------+
`

> **![Figura 1 - Diagrama de Casos de Uso](docs/imagens/diagrama_casos_uso_1764974515484.png)**

**Figura 19 - Arquitetura Geral do Sistema**

### 6.1.2 Padrões Arquiteturais Utilizados

**1. Arquitetura em Camadas (Layered Architecture)**
- **Controller**: Recebe requisições HTTP
- **Service**: Processa lógica de negócio
- **Repository**: Acessa dados

**2. Padrão REST (Representational State Transfer)**
- Comunicação stateless
- Operações via HTTP methods (GET, POST, PUT, DELETE)
- Formato JSON para troca de dados

**3. MVC (Model-View-Controller) Adaptado**
- **Model**: Entidades JPA
- **View**: Frontend React
- **Controller**: Controllers Spring

**4. DTO (Data Transfer Object)**
- Objetos específicos para transferência de dados
- Separa modelo de domínio da API

---

## 6.2 Backend (Spring Boot)

### 6.2.1 Estrutura de Pacotes

`
com.meufinanceiro/
+-- BackendApplication.java          # Classe principal
+-- controllers/                     # Camada de controle (API)
¦   +-- BancoController.java
¦   +-- ContaController.java
¦   +-- LancamentoController.java
¦   +-- PessoaController.java
¦   +-- OrcamentoController.java
¦   +-- ExtratoController.java
+-- services/                        # Camada de negócio
¦   +-- BancoService.java
¦   +-- ContaService.java
¦   +-- LancamentoService.java      # ? Gerenciamento de saldo
¦   +-- PessoaService.java
¦   +-- OrcamentoService.java
¦   +-- ExtratoService.java
+-- repositories/                    # Camada de dados
¦   +-- BancoRepository.java
¦   +-- ContaRepository.java
¦   +-- LancamentoRepository.java
¦   +-- PessoaRepository.java
¦   +-- OrcamentoRepository.java
¦   +-- ExtratoRepository.java
+-- models/                          # Entidades JPA
¦   +-- Banco.java
¦   +-- Conta.java
¦   +-- Lancamento.java
¦   +-- Pessoa.java
¦   +-- Orcamento.java
¦   +-- Extrato.java
+-- dto/                             # Data Transfer Objects
¦   +-- *RequestDTO.java             # DTOs de entrada
¦   +-- *ResponseDTO.java            # DTOs de saída
+-- exceptions/                      # Tratamento de exceções
    +-- GlobalExceptionHandler.java
    +-- ResourceNotFoundException.java
    +-- BadRequestException.java
`

### 6.2.2 Camada de Controllers

**Responsabilidades:**
- Receber requisições HTTP
- Validar entrada via @Valid
- Delegar processamento aos Services
- Retornar respostas HTTP apropriadas

**Exemplo de Controller:**

`java
@RestController
@RequestMapping("/api/lancamentos")
public class LancamentoController {
    
    @Autowired
    private LancamentoService service;
    
    @GetMapping
    public ResponseEntity<List<LancamentoResponseDTO>> findAll() {
        return ResponseEntity.ok(service.findAll());
    }
    
    @PostMapping
    public ResponseEntity<LancamentoResponseDTO> create(
            @Valid @RequestBody LancamentoRequestDTO dto) {
        return new ResponseEntity<>(service.create(dto), HttpStatus.CREATED);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<LancamentoResponseDTO> update(
            @PathVariable Long id,
            @Valid @RequestBody LancamentoRequestDTO dto) {
        return ResponseEntity.ok(service.update(id, dto));
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
`

**Anotações Principais:**
- @RestController: Marca classe como controller REST
- @RequestMapping: Define caminho base
- @GetMapping, @PostMapping, etc.: Mapeiam operações HTTP
- @PathVariable: Extrai variável da URL
- @RequestBody: Converte JSON em objeto Java
- @Valid: Ativa validação do DTO

### 6.2.3 Camada de Services

**Responsabilidades:**
- Implementar lógica de negócio
- Coordenar operações entre repositories
- **Gerenciar transações** (@Transactional)
- Converter entidades em DTOs

**Funcionalidade Crítica: Gerenciamento de Saldo**

O LancamentoService contém lógica essencial para atualização automática de saldos:

`java
@Service
public class LancamentoService {
    
    @Transactional
    public LancamentoResponseDTO create(LancamentoRequestDTO dto) {
        // 1. Validar conta e pessoa existem
        Conta conta = contaRepository.findById(dto.getContaId())
                .orElseThrow(() -> new ResourceNotFoundException("Conta não encontrada"));
        Pessoa pessoa = pessoaRepository.findById(dto.getPessoaId())
                .orElseThrow(() -> new ResourceNotFoundException("Pessoa não encontrada"));
        
        // 2. Criar lançamento
        Lancamento lancamento = new Lancamento();
        lancamento.setDescricao(dto.getDescricao());
        lancamento.setValor(dto.getValor());
        lancamento.setDataLancamento(dto.getDataLancamento());
        lancamento.setTipo(dto.getTipo());
        lancamento.setConta(conta);
        lancamento.setPessoa(pessoa);
        
        // 3. ATUALIZAR SALDO DA CONTA (crucial!)
        atualizarSaldo(conta, dto.getValor(), dto.getTipo(), false);
        
        // 4. Persistir
        return toDTO(lancamentoRepository.save(lancamento));
    }
    
    /**
     * Método crítico: atualiza saldo da conta baseado no tipo de lançamento
     */
    private void atualizarSaldo(Conta conta, BigDecimal valor, String tipo, boolean reverter) {
        BigDecimal valorAjustado = valor;
        
        // Se é DESPESA, torna negativo
        if (tipo.equalsIgnoreCase("DESPESA")) {
            valorAjustado = valorAjustado.negate();
        }
        
        // Se está revertendo, inverte o sinal
        if (reverter) {
            valorAjustado = valorAjustado.negate();
        }
        
        // Aplica ao saldo
        conta.setSaldo(conta.getSaldo().add(valorAjustado));
        contaRepository.save(conta);
    }
}
`

**Transações:**
- @Transactional garante ACID
- Em caso de erro, rollback automático
- Saldo nunca fica inconsistente

### 6.2.4 Camada de Repositories

**Responsabilidades:**
- Abstração de acesso a dados
- Herdam de JpaRepository
- Queries automáticas e customizadas

**Exemplo:**

`java
@Repository
public interface LancamentoRepository extends JpaRepository<Lancamento, Long> {
    
    // Query customizada para buscar lançamentos por período
    List<Lancamento> findByDataLancamentoBetween(LocalDate inicio, LocalDate fim);
}
`

**Métodos Herdados:**
- indAll(): Lista todos
- indById(id): Busca por ID
- save(entity): Persiste ou atualiza
- delete(entity): Remove

### 6.2.5 DTOs (Data Transfer Objects)

**Propósito:**
- Desacoplar modelo de domínio da API
- Controlar quais dados são expostos
- Facilitar versionamento de API

**Tipos:**
- **RequestDTO**: Dados de entrada (sem ID)
- **ResponseDTO**: Dados de saída (com ID e dados relacionados)

**Exemplo - LancamentoResponseDTO:**

`java
public class LancamentoResponseDTO {
    private Long id;
    private String descricao;
    private BigDecimal valor;
    private LocalDate dataLancamento;
    private String tipo;
    private String nomeConta;      // Nome denormalizado
    private String nomePessoa;     // Nome denormalizado
    
    // Getters e Setters...
}
`

**Observação:** DTOs incluem nomes denormalizados (ex: 
omeConta) para evitar múltiplas requisições no frontend.

### 6.2.6 Tratamento de Exceções

**GlobalExceptionHandler:**

Centraliza tratamento de erros retornando respostas HTTP apropriadas:

`java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(404, ex.getMessage());
        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }
    
    @ExceptionHandler(BadRequestException.class)
    public ResponseEntity<ErrorResponse> handleBadRequest(BadRequestException ex) {
        ErrorResponse error = new ErrorResponse(400, ex.getMessage());
        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }
    
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ErrorResponse> handleDataIntegrity(DataIntegrityViolationException ex) {
        ErrorResponse error = new ErrorResponse(409, "Violação de integridade de dados");
        return new ResponseEntity<>(error, HttpStatus.CONFLICT);
    }
}
`

**Códigos HTTP Retornados:**
- 200 OK: Sucesso
- 201 CREATED: Criação bem-sucedida
- 204 NO CONTENT: Exclusão bem-sucedida
- 400 BAD REQUEST: Dados inválidos
- 404 NOT FOUND: Recurso não encontrado
- 409 CONFLICT: Violação de integridade
- 500 INTERNAL SERVER ERROR: Erro Inesperado

---

## 6.3 Frontend (React SPA)

### 6.3.1 Estrutura de Diretórios

`
src/
+-- main.tsx                    # Ponto de entrada
+-- App.tsx                     # Componente raiz
+-- routes/
¦   +-- index.tsx              # Definição de rotas
¦   +-- Route.tsx              # Componente de rota privada
+-- pages/                     # Páginas da aplicação
¦   +-- Login/
¦   +-- Register/
¦   +-- Dashboard/
¦   +-- Bancos/
¦   +-- BancoCreate/
¦   +-- Contas/
¦   +-- Pessoas/
¦   +-- Lancamentos/
¦   +-- Orcamentos/
¦   +-- Extratos/
+-- components/                # Componentes reutilizáveis
¦   +-- Sidebar/
¦   +-- Header/
¦   +-- Card/
¦   +-- Button/
¦   +-- Input/
¦   +-- Select/
¦   +-- Table/
¦   +-- Modal/
¦   +-- Loading/
¦   +-- ExtratoModal/
+-- services/                  # Clientes API
¦   +-- api.ts                # Configuração Axios
¦   +-- auth.ts               # Autenticação
¦   +-- banco.service.ts
¦   +-- conta.service.ts
¦   +-- pessoa.service.ts
¦   +-- lancamento.service.ts
¦   +-- orcamento.service.ts
¦   +-- extrato.service.ts
+-- context/                   # Context API
¦   +-- AuthContext.tsx        # Gerenciamento de autenticação
¦   +-- ThemeContext.tsx       # Tema (light/dark)
+-- styles/                    # Estilos globais
¦   +-- global.ts              # Styled Components globais
¦   +-- theme.ts               # Definição de temas
+-- types/                     # Tipos TypeScript
    +-- index.ts
`

### 6.3.2 Tecnologias e Bibliotecas

**Quadro 14 - Stack do Frontend**

| Biblioteca | Versão | Propósito |
|------------|--------|-----------|
| React | 18.2.0 | Framework UI |
| TypeScript | 5.0.2 | Tipagem estática |
| React Router DOM | 6.18.0 | Roteamento SPA |
| Axios | 1.6.0 | Cliente HTTP |
| Styled Components | 6.1.0 | Estilização CSS-in-JS |
| Recharts | 2.9.0 | Gráficos/visualizações |
| date-fns | 2.30.0 | Manipulação de datas |
| Phosphor React | 1.4.1 | Ícones |
| jsPDF | 3.0.4 | Geração de PDF |
| Vite | 4.4.5 | Build tool |

### 6.3.3 Roteamento

O sistema utiliza **React Router v6** com rotas protegidas.

**Rotas Públicas:**
- /login: Tela de login
- /register: Registro de novos usuários

**Rotas Privadas (requerem autenticação):**
- /dashboard: Painel principal
- /bancos, /bancos/novo, /bancos/:id: Gestão de bancos
- /contas, /contas/nova, /contas/:id: Gestão de contas
- /pessoas, /pessoas/nova, /pessoas/:id: Gestão de pessoas
- /lancamentos, /lancamentos/novo, /lancamentos/:id: Gestão de lançamentos
- /orcamentos, /orcamentos/novo, /orcamentos/:id: Gestão de orçamentos
- /extratos: Geração de extratos

**Componente PrivateRoute:**

`	ypescript
export function PrivateRoute({ title }: { title: string }) {
    const token = localStorage.getItem('token');
    
    if (!token) {
        return <Navigate to="/login" replace />;
    }
    
    return (
        <>
            <Sidebar />
            <Header title={title} />
            <Outlet />
        </>
    );
}
`

### 6.3.4 Serviços de API

**Configuração do Axios:**

`	ypescript
// services/api.ts
import axios from 'axios';

export const api = axios.create({
    baseURL: 'http://localhost:8080/api'
});

// Interceptor para adicionar token em todas as requisições
api.interceptors.request.use(config => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = Bearer \;
    }
    return config;
});

// Interceptor para tratar erros de autenticação
api.interceptors.response.use(
    response => response,
    error => {
        if (error.response?.status === 401) {
            localStorage.removeItem('token');
            window.location.href = '/login';
        }
        return Promise.reject(error);
    }
);
`

**Exemplo de Service:**

`	ypescript
// services/lancamento.service.ts
import { api } from './api';

export interface LancamentoRequestDTO {
    descricao: string;
    valor: number;
    dataLancamento: string;
    tipo: 'RECEITA' | 'DESPESA';
    contaId: number;
    pessoaId: number;
}

export interface LancamentoResponseDTO {
    id: number;
    descricao: string;
    valor: number;
    dataLancamento: string;
    tipo: string;
    nomeConta: string;
    nomePessoa: string;
}

export const lancamentoService = {
    getAll: async () => {
        const response = await api.get<LancamentoResponseDTO[]>('/lancamentos');
        return response.data;
    },
    
    getById: async (id: number) => {
        const response = await api.get<LancamentoResponseDTO>(/lancamentos/\);
        return response.data;
    },
    
    create: async (data: LancamentoRequestDTO) => {
        const response = await api.post<LancamentoResponseDTO>('/lancamentos', data);
        return response.data;
    },
    
    update: async (id: number, data: LancamentoRequestDTO) => {
        const response = await api.put<LancamentoResponseDTO>(/lancamentos/\, data);
        return response.data;
    },
    
    delete: async (id: number) => {
        await api.delete(/lancamentos/\);
    }
};
`

### 6.3.5 Gerenciamento de Estado

**Context API para Autenticação:**

`	ypescript
// context/AuthContext.tsx
interface AuthContextData {
    user: User | null;
    token: string | null;
    login: (email: string, password: string) => Promise<void>;
    logout: () => void;
}

export const AuthContext = createContext<AuthContextData>({} as AuthContextData);

export function AuthProvider({ children }: { children: ReactNode }) {
    const [user, setUser] = useState<User | null>(null);
    const [token, setToken] = useState<string | null>(
        localStorage.getItem('token')
    );
    
    async function login(email: string, password: string) {
        const response = await api.post('/auth/login', { email, password });
        const { token, user } = response.data;
        
        localStorage.setItem('token', token);
        setToken(token);
        setUser(user);
    }
    
    function logout() {
        localStorage.removeItem('token');
        setToken(null);
        setUser(null);
    }
    
    return (
        <AuthContext.Provider value={{ user, token, login, logout }}>
            {children}
        </AuthContext.Provider>
    );
}
`

### 6.3.6 Componentes Estilizados

**Exemplo - Card Component:**

`	ypescript
import styled from 'styled-components';

export const Card = styled.div
    background: var(--background-card);
    border-radius: 12px;
    padding: 2rem;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    transition: box-shadow 0.3s ease;
    
    &:hover {
        box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    }
;
`

---

## 6.4 Segurança

### 6.4.1 Autenticação JWT

**JSON Web Token (JWT)** é utilizado para autenticação stateless.

**Estrutura de um JWT:**
`
header.payload.signature

Exemplo:
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyQGVtYWlsLmNvbSJ9.s8dh3jd9sk2...
`

**Payload (dados do token):**
`json
{
  "sub": "user@email.com",
  "iat": 1701234567,
  "exp": 1701320967
}
`

### 6.4.2 Fluxo de Autenticação

**1. Login:**
`
Usuario ? POST /api/auth/login {email, senha}
Backend ? Valida credenciais
Backend ? Gera token JWT
Backend ? Retorna {token, user}
Frontend ? Armazena token no localStorage
`

**2. Requisições Autenticadas:**
`
Frontend ? GET /api/lancamentos
         ? Header: Authorization: Bearer <token>
Backend ? Valida token
Backend ? Processa requisição
Backend ? Retorna dados
`

**3. Token Expirado:**
`
Frontend ? Requisição com token expirado
Backend ? Retorna 401 Unauthorized
Frontend ? Redireciona para /login
`

### 6.4.3 Criptografia de Senhas

**Backend:**
- Senhas são criptografadas com **BCrypt** antes de serem armazenadas
- Hash gerado com salt aleatório
- **Nunca armazenar senhas em texto plano**

**Exemplo conceitual:**
`
Senha: "minhaSenha123"
Hash BCrypt: ".H3tDvfKr9YK9eX2JB..."
`

### 6.4.4 Validação de Entrada

**Backend:**
- Utiliza @Valid e annotations de validação (Jakarta Validation)
- Exemplos: @NotNull, @NotBlank, @Email, @Size

**Frontend:**
- Validação em tempo real nos formulários
- Feedback visual imediato

### 6.4.5 Proteção contra Ataques

**CORS (Cross-Origin Resource Sharing):**
- Configurado para aceitar requisições apenas de origens conhecidas

**CSRF Protection:**
- JWT dispensa necessidade de tokens CSRF (stateless)

**SQL Injection:**
- Uso de JPA/Hibernate com queries parametrizadas previne SQL injection

**XSS (Cross-Site Scripting):**
- React sanitiza automaticamente dados renderizados

---

## 6.5 Fluxo de Autenticação Detalhado

### 6.5.1 Diagrama de Fluxo

`
+----------+
¦  Usuário ¦
+----------+
     ¦
     ¦ 1. Acessa /login
     ?
+----------------+
¦    Frontend    ¦
¦  (Formulário)  ¦
+----------------+
     ¦
     ¦ 2. POST /api/auth/login
     ¦    {email, senha}
     ?
+----------------------------+
¦    AuthController (API)    ¦
+----------------------------+
     ¦
     ¦ 3. Buscar usuário no DB
     ?
+----------------+
¦   Database     ¦
+----------------+
     ¦
     ¦ 4. Retorna dados do usuário
     ?
+----------------+
¦  AuthService   ¦
+----------------+
     ¦
     ¦ 5. Valida senha (BCrypt)
     ¦ 6. Gera token JWT
     ?
+----------------+
¦    JwtUtil     ¦
+----------------+
     ¦
     ¦ 7. Token gerado
     ?
+----------------+
¦    Frontend    ¦
¦  localStorage  ¦
+----------------+
     ¦
     ¦ 8. Armazena token
     ¦ 9. Redireciona /dashboard
     ?
+------------------+
¦  Dashboard       ¦
¦  (Autenticado)   ¦
+------------------+
`

### 6.5.2 Renovação de Token

**Estratégia atual:** Sem renovação automática
- Token expira após tempo definido (ex: 24 horas)
- Usuário deve fazer login novamente

**Possível evolução (fora do escopo):**
- Refresh tokens
- Renovação silenciosa

---

## 6.6 Implantação

### 6.6.1 Ambiente de Desenvolvimento

**Backend:**
`ash
# Requisitos
- Java JDK 17
- Maven 3.8+

# Executar
mvn spring-boot:run

# Acesso
http://localhost:8080
`

**Frontend:**
`ash
# Requisitos
- Node.js 18+
- npm ou yarn

# Instalar dependências
npm install

# Executar modo desenvolvimento
npm run dev

# Acesso
http://localhost:5173 (Vite)
`

### 6.6.2 Banco de Dados

**Desenvolvimento (H2 - em memória):**
- Configurado em pplication.properties
- Dados perdidos ao parar aplicação
- Console H2: http://localhost:8080/h2-console

**Produção (PostgreSQL - recomendado):**
`properties
spring.datasource.url=jdbc:postgresql://localhost:5432/meucontrole
spring.datasource.username=postgres
spring.datasource.password=senha
spring.jpa.hibernate.ddl-auto=validate
`

### 6.6.3 Build de Produção

**Backend:**
`ash
mvn clean package
java -jar target/backend-0.0.1-SNAPSHOT.jar
`

**Frontend:**
`ash
npm run build
# Gera pasta dist/ com assets otimizados
# Servir com Nginx, Apache, ou similar
`

### 6.6.4 Variáveis de Ambiente

**Backend (pplication.properties):**
`properties
server.port=8080
spring.datasource.url=\
jwt.secret=\
jwt.expiration=\
`

**Frontend (.env):**
`
VITE_API_URL=http://localhost:8080/api
`

---

## 6.7 Fluxo de Dados

### 6.7.1 Fluxo Completo de Criação de Lançamento

`
1. Usuario preenche formulário no Frontend
   ?
2. Frontend valida dados localmente
   ?
3. Frontend envia POST /api/lancamentos
   {
     "descricao": "Salário",
     "valor": 5000.00,
     "dataLancamento": "2024-12-01",
     "tipo": "RECEITA",
     "contaId": 1,
     "pessoaId": 1
   }
   ?
4. LancamentoController recebe requisição
   ?
5. @Valid valida LancamentoRequestDTO
   ?
6. LancamentoService.create(dto)
   +-> Busca Conta (contaRepository)
   +-> Busca Pessoa (pessoaRepository)
   +-> Cria entidade Lancamento
   +-> Inicia @Transactional
   +-> Salva Lancamento
   +-> atualizarSaldo(conta, 5000, "RECEITA", false)
   ¦   +-> conta.saldo += 5000
   ¦   +-> contaRepository.save(conta)
   +-> Commit da transação
   ?
7. Converte Lancamento em LancamentoResponseDTO
   ?
8. Retorna HTTP 201 CREATED com DTO
   ?
9. Frontend recebe resposta
   ?
10. Atualiza interface (lista de lançamentos)
    ?
11. Exibe mensagem de sucesso ao usuário
`

**Em caso de erro em qualquer ponto:**
- Rollback da transação
- Nenhuma alteração persistida
- Erro retornado ao frontend
- Mensagem exibida ao usuário

---









---

## ðŸ–¼ï¸ Galeria de Diagramas e Telas Solicitados

Abaixo estÃ£o os diagramas e telas adicionais solicitados para documentaÃ§Ã£o completa do sistema.

### Diagramas de Casos de Uso Adicionais

**Editar LanÃ§amento**
```mermaid
usecaseDiagram
    actor "UsuÃ¡rio" as User
    usecase "Editar LanÃ§amento" as UC1
    usecase "Validar Dados" as UC2
    User --> UC1
    UC1 ..> UC2 : <<include>>
```

**Excluir LanÃ§amento**
```mermaid
usecaseDiagram
    actor "UsuÃ¡rio" as User
    usecase "Excluir LanÃ§amento" as UC1
    usecase "Confirmar ExclusÃ£o" as UC2
    User --> UC1
    UC1 ..> UC2 : <<include>>
```

**Gerar Extrato**
```mermaid
usecaseDiagram
    actor "UsuÃ¡rio" as User
    usecase "Gerar Extrato" as UC1
    usecase "Selecionar PerÃ­odo" as UC2
    User --> UC1
    UC1 ..> UC2 : <<include>>
```

**Criar OrÃ§amento**
```mermaid
usecaseDiagram
    actor "UsuÃ¡rio" as User
    usecase "Criar OrÃ§amento" as UC1
    User --> UC1
```

### Diagramas de SequÃªncia e Atividades

**SequÃªncia: Registrar LanÃ§amento**
![Diagrama de SequÃªncia do Processo de Registrar LanÃ§amento](docs/imagens/diagrama_sequencia_lancamento_1764976722737.png)

**Atividades: Gerar Extrato**
```mermaid
flowchart TD
    A[InÃ­cio] --> B[Selecionar Conta e PerÃ­odo]
    B --> C{Dados VÃ¡lidos?}
    C -- NÃ£o --> B
    C -- Sim --> D[Solicitar Extrato]
    D --> E[Buscar LanÃ§amentos]
    E --> F[Calcular Totais]
    F --> G[Exibir RelatÃ³rio]
    G --> H[Fim]
```

**MÃ¡quina de Estados: LanÃ§amento**
```mermaid
stateDiagram-v2
    [*] --> Novo
    Novo --> Validado
    Validado --> Persistido
    Persistido --> Ativo : Saldo Atualizado
    Ativo --> EmEdicao : Editar
    EmEdicao --> Ativo : Salvar
    Ativo --> Excluido : Excluir
    Excluido --> [*]
```

### Mapa de NavegaÃ§Ã£o

```mermaid
graph TD
    Login --> Dashboard
    Dashboard --> Bancos
    Dashboard --> Contas
    Dashboard --> Pessoas
    Dashboard --> Lancamentos
    Dashboard --> Orcamentos
    Dashboard --> Extratos
```

### Wireframes e ProtÃ³tipos (Screenshots do Sistema)

**Wireframe do Dashboard**
![Wireframe do Dashboard](docs/imagens/wireframe_dashboard.png)

**Wireframe da Tela de LanÃ§amentos**
![Wireframe da Tela de LanÃ§amentos](docs/imagens/wireframe_lancamentos.png)

**Wireframe da Tela de Contas**
![Wireframe da Tela de Contas](docs/imagens/wireframe_contas.png)

**Wireframe da Tela de Extratos**
![Wireframe da Tela de Extratos](docs/imagens/wireframe_extratos.png)

**ProtÃ³tipo Final do Dashboard**
![ProtÃ³tipo Final do Dashboard](docs/imagens/proto_final_dashboard.png)

**ProtÃ³tipo da Tela de LanÃ§amentos**
![ProtÃ³tipo da Tela de LanÃ§amentos](docs/imagens/proto_lancamentos.png)

**ProtÃ³tipo da Tela de OrÃ§amentos**
![ProtÃ³tipo da Tela de OrÃ§amentos](docs/imagens/proto_orcamentos.png)

**ProtÃ³tipo da Tela de Extratos**
![ProtÃ³tipo da Tela de Extratos](docs/imagens/proto_extratos.png)

### Diagramas de Arquitetura e Fluxos

**Arquitetura TrÃªs Camadas (Frontend â†’ Backend â†’ BD)**
![Arquitetura Geral](docs/imagens/diagrama_arquitetura_geral_1764976741833.png)

**Camadas Backend (Controller â†’ Service â†’ Repository â†’ BD)**
![Diagrama das Camadas Backend](docs/imagens/diagrama_camadas_backend.png)

**Componentes SPA**
![Diagrama de Componentes SPA](docs/imagens/diagrama_componentes_spa.png)

**Fluxo de Login e ValidaÃ§Ã£o**
![Fluxo de Login e Validação](docs/imagens/fluxo_login_validacao.png)

**Fluxo Completo do Sistema**
```mermaid
graph LR
    User((UsuÃ¡rio)) <--> Frontend[React SPA]
    Frontend <-->|JSON/HTTP| Backend[Spring Boot]
    Backend <-->|JPA| BD[(PostgreSQL)]
```


---

## ðŸ–¼ï¸ Galeria de Diagramas e Telas Solicitados

Abaixo estÃ£o os diagramas e telas adicionais solicitados para documentaÃ§Ã£o completa do sistema.

### Diagramas de Casos de Uso Adicionais

**Editar LanÃ§amento**
![Diagrama do Caso de Uso Editar LanÃ§amento](docs/imagens/uc_editar_lancamento.png)

**Excluir LanÃ§amento**
![Diagrama do Caso de Uso Excluir LanÃ§amento](docs/imagens/uc_excluir_lancamento.png)

**Gerar Extrato**
![Diagrama do Caso de Uso Gerar Extrato](docs/imagens/uc_gerar_extrato.png)

**Criar OrÃ§amento**
![Diagrama do Caso de Uso Criar OrÃ§amento](docs/imagens/uc_criar_orcamento.png)

### Diagramas de SequÃªncia e Atividades

**SequÃªncia: Registrar LanÃ§amento**
![Diagrama de SequÃªncia do Processo de Registrar LanÃ§amento](docs/imagens/diagrama_sequencia_lancamento_1764976722737.png)

**Atividades: Gerar Extrato**
![Diagrama de Atividades do Processo de Gerar Extrato](docs/imagens/atividades_gerar_extrato.png)

**MÃ¡quina de Estados: LanÃ§amento**
![Diagrama de MÃ¡quina de Estados da Classe LanÃ§amento](docs/imagens/maquina_estados_lancamento.png)

### Mapa de NavegaÃ§Ã£o

```mermaid
graph TD
    Login --> Dashboard
    Dashboard --> Bancos
    Dashboard --> Contas
    Dashboard --> Pessoas
    Dashboard --> Lancamentos
    Dashboard --> Orcamentos
    Dashboard --> Extratos
```

### Wireframes e ProtÃ³tipos (Screenshots do Sistema)

**Wireframe do Dashboard**
![Wireframe do Dashboard](docs/imagens/wireframe_dashboard.png)

**Wireframe da Tela de LanÃ§amentos**
![Wireframe da Tela de LanÃ§amentos](docs/imagens/wireframe_lancamentos.png)

**Wireframe da Tela de Contas**
![Wireframe da Tela de Contas](docs/imagens/wireframe_contas.png)

**Wireframe da Tela de Extratos**
![Wireframe da Tela de Extratos](docs/imagens/wireframe_extratos.png)

**Wireframe da Tela de OrÃ§amentos**
![Wireframe da Tela de OrÃ§amentos](docs/imagens/wireframe_orcamentos.png)

**ProtÃ³tipo Final do Dashboard**
![ProtÃ³tipo Final do Dashboard](docs/imagens/proto_final_dashboard.png)

**ProtÃ³tipo da Tela de LanÃ§amentos**
![ProtÃ³tipo da Tela de LanÃ§amentos](docs/imagens/proto_lancamentos.png)

**ProtÃ³tipo da Tela de OrÃ§amentos**
![ProtÃ³tipo da Tela de OrÃ§amentos](docs/imagens/proto_orcamentos.png)

**ProtÃ³tipo da Tela de Extratos**
![ProtÃ³tipo da Tela de Extratos](docs/imagens/proto_extratos.png)

### Diagramas de Arquitetura e Fluxos

**Arquitetura TrÃªs Camadas (Frontend â†’ Backend â†’ BD)**
![Arquitetura Geral](docs/imagens/diagrama_arquitetura_geral_1764976741833.png)

**Camadas Backend (Controller â†’ Service â†’ Repository â†’ BD)**
![Diagrama das Camadas Backend](docs/imagens/diagrama_camadas_backend.png)

**Componentes SPA**
![Diagrama de Componentes SPA](docs/imagens/diagrama_componentes_spa.png)

**Fluxo de Login e ValidaÃ§Ã£o**
![Diagrama do Fluxo de Login e ValidaÃ§Ã£o](docs/imagens/fluxo_login_validacao.png)

**Fluxo Completo do Sistema**
![Fluxo Completo entre UsuÃ¡rio, Frontend, Backend e BD](docs/imagens/fluxo_completo_sistema.png)




