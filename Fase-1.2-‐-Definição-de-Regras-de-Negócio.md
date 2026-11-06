[[English|Phase-1.2-Business-Rules-English]] | Português

# Fase 1.2 - Definição de Regras de Negócio

## Objetivo

Este documento define as regras de negócio da Fase 1 do projeto Workout Manager. As regras descritas nesta etapa estabelecem as restrições, comportamentos e relacionamentos que deverão ser respeitados pelo sistema durante sua implementação.

## Regras de Negócio

| ID | Regra |
|----|--------|
| RN01 | Para cadastro de usuários, o email deve ser único. |
| RN02 | As senhas dos usuários deverão ser armazenadas exclusivamente em formato criptografado. |
| RN03 | Os exercícios importados da API deverão ser persistidos localmente para evitar consultas recorrentes. |
| RN04 | Um exercício pode aparecer em múltiplos treinos. |
| RN05 | Um exercício não pode se repetir em um mesmo treino. |
| RN06 | Um treino pode conter múltiplos exercícios. |
| RN07 | Os detalhes de um exercício são: nome, imagem, descrição e grupo muscular. |
| RN08 | O usuário deve escolher estritamente entre os exercícios fornecidos pela API (por enquanto). |
| RN09 | O usuário não pode editar os exercícios. |
| RN10 | Todo treino deverá possuir um nome. |
| RN11 | Ao excluir um usuário, seus treinos também deverão ser excluídos. |
| RN12 | Um treino poderá conter entre 0 e 18 exercícios. |
| RN13 | Um usuário possui acesso exclusivo aos seus próprios treinos. |
| RN14 | Exercícios importados que não possuírem todos os atributos obrigatórios deverão ser ignorados durante o processo de importação. |
| RN15 | Caso a API forneça um exercício duplicado, o segundo deverá ser descartado. |
| RN16 | Caso haja necessidade, o(s) desenvolvedor(es) poderá(ão) cadastrar novos exercícios manualmente. |
| RN17 | Um treino deverá pertencer a apenas um usuário. |
| RN18 | Um usuário poderá possuir múltiplos treinos. |
| RN19 | Um treino pode existir sem exercícios cadastrados para permitir sua edição posterior. |
| RN20 | Um exercício removido de um treino não deverá ser removido do catálogo geral. |

## Situação da Fase

**Status:** Concluída

**Data de conclusão:** 09/06/2026

**Próxima etapa:** Fase 1.3 - Casos de Uso