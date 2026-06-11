# Fase 1.4 - Diagrama Entidade-Relacionamento (DER)

## Objetivo

Esta etapa tem como objetivo identificar as entidades do domínio do sistema, seus atributos, relacionamentos e cardinalidades, servindo como base para a modelagem do banco de dados da aplicação.

---

## 1.4.1 - Identificação das Entidades

| Entidade | Descrição |
|-----------|-----------|
| Usuário | Representa o usuário autenticado do sistema. |
| Treino | Representa um treino criado pelo usuário. |
| Exercício | Representa um exercício disponível para utilização nos treinos. |
| TreinoExercicio | Entidade associativa responsável por relacionar treinos e exercícios, armazenando informações específicas da execução do exercício em cada treino. |

---

## 1.4.2 - Levantamento de Atributos

### Usuário

| Atributo | Tipo |
|-----------|--------|
| id_usuario | BIGINT |
| email | VARCHAR |
| senha | VARCHAR |

### Treino

| Atributo | Tipo |
|-----------|--------|
| id_treino | BIGINT |
| id_usuario (FK) | BIGINT |
| nome | VARCHAR |

### Exercício

| Atributo | Tipo |
|-----------|--------|
| id_exercicio | BIGINT |
| nome | VARCHAR |
| descricao | VARCHAR |
| imagem | VARCHAR |
| grupo_muscular | VARCHAR |

### TreinoExercicio

| Atributo | Tipo |
|-----------|--------|
| id_treino_exercicio | BIGINT |
| id_treino (FK) | BIGINT |
| id_exercicio (FK) | BIGINT |
| carga | DECIMAL |
| series | INTEGER |
| repeticoes | INTEGER |

---

## 1.4.3 - Relacionamentos

| Entidade A | Entidade B | Relacionamento |
|------------|------------|----------------|
| Usuário | Treino | One-to-Many |
| Treino | Exercício | Many-to-Many (implementado através da entidade associativa TreinoExercicio) |

---

## 1.4.4 - Cardinalidades

| Relacionamento | Cardinalidade |
|----------------|---------------|
| Usuário → Treino | 1 : N |
| Treino → TreinoExercicio | 1 : N |
| Exercício → TreinoExercicio | 1 : N |

---

## 1.4.5 - Diagrama Entidade-Relacionamento

<img width="388" height="787" alt="DER drawio" src="https://github.com/user-attachments/assets/82234158-eea0-407d-be3c-054f0fb18ad1" />

## Decisões de Projeto

- Utilização de chave simples (`id_treino_exercicio`) na entidade associativa.
- Padronização dos identificadores utilizando o formato `id_entidade`.
- Armazenamento de carga, séries e repetições na entidade associativa `TreinoExercicio`.
- Evoluções futuras poderão incluir uma entidade específica para controle individual de séries e progressão de carga.

---

## Código PlantUML

```plantuml
@startuml

entity "Usuario" {

* id_usuario : BIGINT

--

email : VARCHAR

senha : VARCHAR

}

entity "Treino" {

* id_treino : BIGINT

--

+ id_usuario : BIGINT

nome : VARCHAR

}

entity "TreinoExercicio" {

* id_treino_exercicio : BIGINT

--

+ id_treino : BIGINT

+ id_exercicio : BIGINT

carga : DECIMAL

series : INTEGER

repeticoes : INTEGER

}

entity "Exercicio" {

* id_exercicio : BIGINT

--

nome : VARCHAR

descricao : VARCHAR

imagem : VARCHAR

grupo_muscular : VARCHAR

}

Usuario ||--o{ Treino

Treino ||--o{ TreinoExercicio

Exercicio ||--o{ TreinoExercicio

@enduml
```

---

## Situação da Fase

| Item | Status |
|--------|--------|
| Identificação das Entidades | ✅ Concluído |
| Levantamento de Atributos | ✅ Concluído |
| Relacionamentos | ✅ Concluído |
| Cardinalidades | ✅ Concluído |
| DER | ✅ Concluído |

### Status da Fase

**Concluída**

**Data de conclusão:** 10/06/2026

**Próxima etapa:** Fase 1.5 - Diagrama de Classes