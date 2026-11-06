English | [[Português|Fase-1.2-‐-Definição-de-Regras-de-Negócio]]

# Phase 1.2 - Business Rule Definition

## Objective

This document defines the business rules for Phase 1 of the Workout Manager project. The rules described at this stage establish the constraints, behaviors, and relationships that the system must respect during implementation.

## Business Rules

| ID | Rule |
|----|------|
| RN01 | Each user's email address must be unique at registration. |
| RN02 | User passwords must be stored exclusively in encrypted form. |
| RN03 | Exercises imported from the API must be persisted locally to avoid repeated requests. |
| RN04 | An exercise can appear in multiple workouts. |
| RN05 | An exercise cannot appear more than once in the same workout. |
| RN06 | A workout can contain multiple exercises. |
| RN07 | Exercise details consist of a name, image, description, and muscle group. |
| RN08 | Users must choose exclusively from the exercises provided by the API (for now). |
| RN09 | Users cannot edit exercises. |
| RN10 | Every workout must have a name. |
| RN11 | When a user is deleted, their workouts must also be deleted. |
| RN12 | A workout can contain between 0 and 18 exercises. |
| RN13 | Users have access exclusively to their own workouts. |
| RN14 | Imported exercises missing any required attributes must be skipped during import. |
| RN15 | If the API provides a duplicate exercise, the second occurrence must be discarded. |
| RN16 | If necessary, the developer(s) may add new exercises manually. |
| RN17 | A workout must belong to only one user. |
| RN18 | A user can have multiple workouts. |
| RN19 | A workout can exist without any exercises so that it can be edited later. |
| RN20 | An exercise removed from a workout must not be removed from the general catalog. |

## Phase Status

**Status:** Completed

**Completion date:** 9 June 2026

**Next step:** Phase 1.3 - Use Cases
