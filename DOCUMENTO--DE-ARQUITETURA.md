 DOCUMENTO DE ARQUITETURA DE SOFTWARE
Sistema de Notificação Escolar via SMS


## 1. Introdução
#1.1 Objetivo

Este documento descreve a arquitetura do Sistema de Notificação Escolar via SMS, detalhando sua estrutura, componentes, organização tecnológica e decisões arquiteturais adotadas.

#1.2 Escopo

O sistema será responsável por:

Registrar ocorrências disciplinares;

Enviar notificações via SMS;

Armazenar histórico de ocorrências;

Gerar relatórios administrativos;

Controlar níveis de acesso dos usuários.

## 2. Visão Geral da Arquitetura

O sistema adotará uma arquitetura baseada em camadas (Layered Architecture), composta por:

Camada de Apresentação

Camada de Aplicação (Lógica de Negócio)

Camada de Dados

 Serviço Externo de SMS

## 3. Modelo Arquitetural
3.1 Arquitetura em Camadas
  Camada de Apresentação (Frontend)

Responsável por:

Interface gráfica do usuário;

Cadastro de alunos e responsáveis;

Registro de ocorrências;

Visualização de relatórios.

Tecnologias possíveis:

HTML, CSS, JavaScript

Framework web (ex: React ou Vue)

Ou aplicação web simples com PHP

 Camada de Aplicação (Backend)

Responsável por:

Processamento das regras de negócio;

Validação de dados;

Controle de permissões;

Acionamento do envio de SMS;

Geração de relatórios.

Tecnologias possíveis:

Node.js

Python (Django/Flask)

Java (Spring)

PHP

 Camada de Dados

Responsável por:

Armazenamento de alunos;

Registro de ocorrências;

Histórico de notificações;

Controle de usuários.

Banco de dados:

MySQL

PostgreSQL

  Serviço Externo de SMS

Responsável por:

Enviar mensagens para os responsáveis;

Retornar status de envio (enviado, falha, entregue).

Exemplos:

Twilio

Zenvia

API de operadora

## 4. Diagrama Conceitual da Arquitetura

Fluxo simplificado:

Usuário (Professor)
↓
Interface Web
↓
Servidor (Lógica de Negócio)
↓
Banco de Dados
↓
Serviço de SMS
↓
Responsável recebe mensagem

## 5. Componentes Principais
5.1 Módulo de Cadastro

Cadastro de alunos

Cadastro de responsáveis

Cadastro de turmas

5.2 Módulo de Ocorrências

Registro disciplinar

Validação da ocorrência

Histórico por aluno

5.3 Módulo de Notificação

Geração automática de mensagem

Integração com API de SMS

Registro de status de envio

5.4 Módulo de Relatórios

Relatórios por período

Relatórios por aluno

Relatórios por turma

5.5 Módulo de Segurança

Login e senha

Níveis de permissão

Controle de acesso

## 6. Requisitos Arquiteturais

Sistema web acessível via navegador;

Arquitetura escalável;

Baixo acoplamento entre módulos;

Separação entre interface e lógica;

Armazenamento seguro de dados.

## 7. Requisitos de Segurança

Autenticação obrigatória;

Criptografia de senhas;

Controle de acesso por perfil (Professor, Gestor, Diretor);

Proteção de dados conforme LGPD.

## 8. Decisões Arquiteturais

Uso de arquitetura em camadas para facilitar manutenção;

Separação do serviço de SMS como componente externo;

Centralização de dados em banco relacional;

Estrutura modular para futuras expansões.

## 9. Escalabilidade

O sistema poderá evoluir para:

Aplicativo mobile;

Notificações por e-mail;

Integração com sistema de notas;

Painel para responsáveis acompanharem em tempo real.

## 10. Conclusão

A arquitetura proposta garante:

Organização estrutural clara;

Separação de responsabilidades;

Segurança no armazenamento de dados;

Facilidade de manutenção e expansão futura.