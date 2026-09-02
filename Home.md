# Visão geral

## Objetivo

Demonstrar que o **Oracle Deep Data Security** aplica autorização diretamente no banco, independentemente de o SQL ter sido escrito manualmente ou gerado pelo Ask Oracle / Select AI.

Fluxo alvo:

```text
End User
   ↓
Ask Oracle / APEX
   ↓
NL2SQL
   ↓
SQL gerado
   ↓
Oracle Deep Data Security
   ↓
Somente dados autorizados
```

## Tabela protegida

Schema:

```text
SELECT_AI_USER
```

Tabela:

```text
EMPLOYEE_COMPENSATION
```

Dados do laboratório:

| EMPLOYEE_NAME | MANAGER_NAME | SALARY | SSN |
|---|---|---:|---|
| Marvin | Victoria | 175000 | 205-92-3421 |
| John | Marvin | 98000 | 123-45-6789 |
| Emma | Marvin | 114000 | 505-55-1234 |

## Usuários finais locais

- `MARVIN`
- `JOHN`
- `EMMA`

## Data Roles

- `EMPLOYEE_ROLE`
- `MANAGER_ROLE`

Atribuições:

```text
MARVIN -> EMPLOYEE_ROLE + MANAGER_ROLE
JOHN   -> EMPLOYEE_ROLE
EMMA   -> EMPLOYEE_ROLE
```
