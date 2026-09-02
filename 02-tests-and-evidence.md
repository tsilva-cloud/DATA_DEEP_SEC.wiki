# Testes e evidências

## 1. MARVIN

Conexão direta ao Autonomous Database usando SQLcl:

```text
MARVIN@adblakehouse_medium
```

Consulta:

```sql
SELECT employee_name,
       salary,
       ssn
FROM SELECT_AI_USER.EMPLOYEE_COMPENSATION;
```

Resultado observado:

```text
EMPLOYEE_NAME   SALARY   SSN
--------------  -------  -----------
Marvin          175000   205-92-3421
John             98000   NULL
Emma            114000   NULL
```

Interpretação:

- Marvin vê a própria linha por `EMPLOYEE_OWN_RECORD`.
- Como também possui `MANAGER_ROLE`, vê John e Emma.
- O `SSN` dos subordinados é ocultado por `MANAGER_REPORTS`.

### Evidência

![MARVIN - Deep Data Security](../docs/images/01-marvin-direct-logon.png)

---

## 2. JOHN

Consulta:

```sql
SELECT employee_name,
       manager_name,
       salary,
       ssn
FROM SELECT_AI_USER.EMPLOYEE_COMPENSATION;
```

Resultado observado:

```text
EMPLOYEE_NAME   MANAGER_NAME   SALARY   SSN
--------------  -------------  -------  -----------
John            Marvin          98000   123-45-6789
```

Interpretação:

- John possui somente `EMPLOYEE_ROLE`.
- Enxerga apenas sua própria linha.
- Não enxerga Marvin nem Emma.
- O próprio SSN permanece visível.

> Screenshot pendente: adicionar como `docs/images/04-john-direct-logon.png`.

---

## 3. EMMA

Consulta:

```sql
SELECT employee_name,
       manager_name,
       salary,
       ssn
FROM SELECT_AI_USER.EMPLOYEE_COMPENSATION;
```

Resultado observado:

```text
EMPLOYEE_NAME   MANAGER_NAME   SALARY   SSN
--------------  -------------  -------  -----------
Emma            Marvin         114000   505-55-1234
```

Validação adicional:

```sql
SELECT ORA_END_USER_CONTEXT.username
FROM dual;
```

Resultado:

```text
"EMMA"
```

Interpretação:

- Emma possui somente `EMPLOYEE_ROLE`.
- Enxerga apenas sua própria linha.
- O contexto do Deep Data Security foi estabelecido corretamente.

> Screenshot pendente: adicionar como `docs/images/05-emma-direct-logon.png`.

---

## Matriz final de validação

| Teste | MARVIN | JOHN | EMMA |
|---|---:|---:|---:|
| Contexto de end user ativo | ✅ | ✅ | ✅ |
| Vê própria linha | ✅ | ✅ | ✅ |
| Vê John | ✅ | ✅ próprio | ❌ |
| Vê Emma | ✅ | ❌ | ✅ próprio |
| Vê SSN próprio | ✅ | ✅ | ✅ |
| Vê SSN de subordinado | ❌ (NULL) | N/A | N/A |

## Conclusão

O enforcement está ocorrendo no **database**, não na aplicação.

Mesmo que uma aplicação gere uma consulta ampla como:

```sql
SELECT employee_name, salary, ssn
FROM SELECT_AI_USER.EMPLOYEE_COMPENSATION;
```

o resultado final é restringido conforme o `ORA_END_USER_CONTEXT` e os Data Roles do usuário.
