[[English|Phase-1.1-Requirements-Gathering-English]] | Português

# Fase 1.1 - Levantamento de Requisitos

## Objetivo

Este documento define os requisitos da Fase 1 do projeto Workout Manager. Os requisitos levantados nesta etapa descrevem as funcionalidades que o sistema deverá oferecer (Requisitos Funcionais) e as características técnicas e restrições que deverão ser respeitadas durante seu desenvolvimento (Requisitos Não Funcionais).

O objetivo desta fase é estabelecer uma visão clara do escopo inicial do sistema, servindo como base para as etapas de Regras de Negócio, Casos de Uso, Modelagem e Implementação.

## Requisitos Funcionais (RF)

| Código | Descrição |
|---------|------------|
| RF01 | O sistema deverá permitir o cadastro de usuários. |
| RF02 | O sistema deverá permitir a autenticação de usuários. |
| RF03 | O sistema deverá permitir o encerramento da sessão do usuário. |
| RF04 | O sistema deverá importar exercícios a partir da API ExerciseDB. |
| RF05 | O sistema deverá permitir ao usuário criar um treino. |
| RF06 | O sistema deverá permitir ao usuário editar um treino. |
| RF07 | O sistema deverá permitir ao usuário excluir um treino. |
| RF08 | O sistema deverá permitir visualizar os exercícios associados a um treino. |
| RF09 | O sistema deverá permitir a listagem de exercícios disponíveis para escolha. |
| RF10 | O sistema deverá permitir a busca de um exercício por nome. |
| RF11 | O sistema deverá permitir adicionar um exercício a um treino. |
| RF12 | O sistema deverá permitir remover um exercício de um treino. |
| RF13 | O sistema deverá permitir visualizar detalhes de um exercício. |
| RF14 | O sistema deverá permitir a listagem dos treinos cadastrados pelo usuário. |

---

## Requisitos Não Funcionais (RNF)

| Código | Descrição |
|---------|------------|
| RNF01 | O sistema deverá manter os dados persistidos em um banco de dados relacional. |
| RNF02 | O sistema deverá utilizar integração com API externa para obtenção do catálogo de exercícios. |
| RNF03 | O sistema deverá restringir o acesso aos dados de treino apenas ao usuário autenticado proprietário dos dados. |
| RNF04 | O sistema deverá armazenar as senhas de forma segura com criptografia. |
| RNF05 | O sistema deverá ser compatível com dispositivos móveis. |
| RNF06 | Ao encerrar a sessão, o sistema deverá invalidar a autenticação do usuário e impedir acesso às funcionalidades protegidas até que novo login seja realizado. |
| RNF07 | O sistema deverá estar disponível através de navegadores modernos compatíveis com HTML5, CSS3 e JavaScript. |
| RNF08 | O sistema deverá carregar qualquer página em até 3 segundos. |
| RNF09 | O sistema deverá permitir acesso múltiplo simultâneo. |

---

## Observações

- Os requisitos foram identificados durante a Fase 1.1 do projeto.
- As regras de negócio serão detalhadas em uma fase posterior.
- Os requisitos poderão sofrer refinamentos durante as próximas etapas de análise e modelagem.

## Situação da Fase

**Status:** Concluída

**Data de conclusão:** 08/06/2026

**Próxima etapa:** Fase 1.2 - Definição de Regras de Negócio