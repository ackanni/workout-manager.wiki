English | [[Português|Fase-1.1-‐-Levantamento-de-Requisitos]]

# Phase 1.1 - Requirements Gathering

## Objective

This document defines the requirements for Phase 1 of the Workout Manager project. The requirements gathered at this stage describe the features the system must provide (functional requirements) and the technical characteristics and constraints that must be respected during development (non-functional requirements).

The objective of this phase is to establish a clear view of the system's initial scope, serving as the basis for the Business Rules, Use Cases, Modeling, and Implementation stages.

## Functional Requirements (RF)

| Code | Description |
|------|-------------|
| RF01 | The system must allow user registration. |
| RF02 | The system must allow user authentication. |
| RF03 | The system must allow users to log out. |
| RF04 | The system must import exercises from the ExerciseDB API. |
| RF05 | The system must allow users to create a workout. |
| RF06 | The system must allow users to edit a workout. |
| RF07 | The system must allow users to delete a workout. |
| RF08 | The system must allow users to view the exercises associated with a workout. |
| RF09 | The system must list the exercises available for selection. |
| RF10 | The system must allow users to search for an exercise by name. |
| RF11 | The system must allow users to add an exercise to a workout. |
| RF12 | The system must allow users to remove an exercise from a workout. |
| RF13 | The system must allow users to view exercise details. |
| RF14 | The system must list the workouts created by the user. |

---

## Non-Functional Requirements (RNF)

| Code | Description |
|------|-------------|
| RNF01 | The system must persist data in a relational database. |
| RNF02 | The system must integrate with an external API to obtain the exercise catalog. |
| RNF03 | The system must restrict access to workout data to the authenticated user who owns it. |
| RNF04 | The system must store passwords securely using encryption. |
| RNF05 | The system must be compatible with mobile devices. |
| RNF06 | When a user logs out, the system must invalidate their authentication and prevent access to protected features until they log in again. |
| RNF07 | The system must be accessible through modern browsers compatible with HTML5, CSS3, and JavaScript. |
| RNF08 | The system must load any page within 3 seconds. |
| RNF09 | The system must support simultaneous access by multiple users. |

---

## Notes

- The requirements were identified during Phase 1.1 of the project.
- Business rules will be detailed in a later phase.
- The requirements may be refined during subsequent analysis and modeling stages.

## Phase Status

**Status:** Completed

**Completion date:** 8 June 2026

**Next step:** Phase 1.2 - Business Rule Definition
