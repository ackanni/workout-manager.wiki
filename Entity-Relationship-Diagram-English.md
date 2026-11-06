English | [[Português|Diagrama-Entidade-Relacionamento]]

# Phase 1.4 - Entity-Relationship Diagram (ERD)

## Objective

The objective of this stage is to identify the system's domain entities, their attributes, relationships, and cardinalities, providing the basis for modeling the application's database.

---

## 1.4.1 - Entity Identification

Original entity and attribute identifiers are retained to match the database model; English meanings are provided below.

| Entity | English Name | Description |
|--------|--------------|-------------|
| Usuário | User | Represents the authenticated system user. |
| Treino | Workout | Represents a workout created by a user. |
| Exercício | Exercise | Represents an exercise available for use in workouts. |
| TreinoExercicio | WorkoutExercise | Associative entity linking workouts and exercises, storing information specific to performing each exercise in each workout. |

---

## 1.4.2 - Attribute Identification

### User (Usuário)

| Attribute | English Meaning | Type |
|-----------|-----------------|------|
| id_usuario | User ID | BIGINT |
| email | Email | VARCHAR |
| senha | Password | VARCHAR |

### Workout (Treino)

| Attribute | English Meaning | Type |
|-----------|-----------------|------|
| id_treino | Workout ID | BIGINT |
| id_usuario (FK) | User ID (foreign key) | BIGINT |
| nome | Name | VARCHAR |

### Exercise (Exercício)

| Attribute | English Meaning | Type |
|-----------|-----------------|------|
| id_exercicio | Exercise ID | BIGINT |
| nome | Name | VARCHAR |
| descricao | Description | VARCHAR |
| imagem | Image | VARCHAR |
| grupo_muscular | Muscle group | VARCHAR |

### WorkoutExercise (TreinoExercicio)

| Attribute | English Meaning | Type |
|-----------|-----------------|------|
| id_treino_exercicio | Workout-exercise ID | BIGINT |
| id_treino (FK) | Workout ID (foreign key) | BIGINT |
| id_exercicio (FK) | Exercise ID (foreign key) | BIGINT |
| carga | Weight | DECIMAL |
| series | Sets | INTEGER |
| repeticoes | Repetitions | INTEGER |

---

## 1.4.3 - Relationships

| Entity A | Entity B | Relationship |
|----------|----------|--------------|
| User | Workout | One-to-Many |
| Workout | Exercise | Many-to-Many (implemented through the TreinoExercicio associative entity) |

---

## 1.4.4 - Cardinalities

| Relationship | Cardinality |
|--------------|-------------|
| User → Workout | 1 : N |
| Workout → WorkoutExercise | 1 : N |
| Exercise → WorkoutExercise | 1 : N |

---

## 1.4.5 - Entity-Relationship Diagram

Original diagram (Portuguese identifiers); the English equivalents are listed above.

<img width="388" height="787" alt="Entity-relationship diagram (Portuguese identifiers)" src="https://github.com/user-attachments/assets/82234158-eea0-407d-be3c-054f0fb18ad1" />

## Design Decisions

- Use a single-column key (`id_treino_exercicio`) in the associative entity.
- Standardize identifiers using the `id_entidade` format (meaning `id_entity`).
- Store weight, sets, and repetitions in the `TreinoExercicio` associative entity.
- Future enhancements may include a dedicated entity for tracking individual sets and weight progression.

---

## Phase Status

| Item | Status |
|------|--------|
| Entity Identification | ✅ Completed |
| Attribute Identification | ✅ Completed |
| Relationships | ✅ Completed |
| Cardinalities | ✅ Completed |
| ERD | ✅ Completed |

### Phase Status

**Completed**

**Completion date:** 10 June 2026

**Next step:** Phase 1.5 - Class Diagram
