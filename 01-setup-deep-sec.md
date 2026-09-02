# Setup do Deep Data Security

## Data Grant — acesso ao próprio registro

```sql
CREATE DATA GRANT EMPLOYEE_OWN_RECORD AS
  SELECT
  ON SELECT_AI_USER.EMPLOYEE_COMPENSATION
  WHERE UPPER(EMPLOYEE_NAME) = ORA_END_USER_CONTEXT.USERNAME
  TO EMPLOYEE_ROLE;
```

Essa política permite que cada usuário final veja sua própria linha completa.

## Data Grant — acesso do gerente aos subordinados

```sql
CREATE DATA GRANT MANAGER_REPORTS AS
  SELECT(ALL COLUMNS EXCEPT SSN)
  ON SELECT_AI_USER.EMPLOYEE_COMPENSATION
  WHERE UPPER(MANAGER_NAME) = ORA_END_USER_CONTEXT.USERNAME
  TO MANAGER_ROLE;
```

Essa política permite que um gerente veja os subordinados, mas não o SSN deles.

## Verificação do contexto

```sql
SELECT ORA_END_USER_CONTEXT.username
FROM dual;
```

Quando conectado diretamente como `MARVIN`, o resultado esperado é:

```text
"MARVIN"
```
