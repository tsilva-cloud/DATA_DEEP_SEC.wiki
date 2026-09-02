# Integração com Ask Oracle / APEX

## Estado atual

Foi criado um teste simples no APEX:

```sql
SELECT :APP_USER AS apex_user,
       ORA_END_USER_CONTEXT.username AS deep_sec_user
FROM dual;
```

Resultado observado:

```text
APEX_USER       DEEP_SEC_USER
--------------  -------------
SELECT_AI_USER  NULL
```

### Evidência

![APEX sem EndUserSecurityContext](../docs/images/02-apex-context-null.png)

Isso prova que o APEX está executando a sessão da aplicação, mas o **EndUserSecurityContext ainda não está sendo propagado ao banco**.

## Tentativa de login direto via ORDS

Usuários locais do Deep Data Security não funcionam como um schema normal de ORDS/Database Actions.

### Evidência

![ORDS - local end user login](../docs/images/03-ords-local-end-user-login-fails.png)

## Próxima etapa

O objetivo é obter este comportamento:

```text
APP_USER = MARVIN
ORA_END_USER_CONTEXT.username = MARVIN
```

dentro do fluxo utilizado pelo Ask Oracle.

Arquitetura desejada:

```text
MARVIN
  ↓
Ask Oracle / APEX
  ↓
camada de conexão
  ↓
EndUserSecurityContext = MARVIN
  ↓
SELECT AI / NL2SQL
  ↓
Deep Data Security
  ↓
resultado autorizado
```

A parte de Data Roles e Data Grants já está validada. O trabalho restante é exclusivamente a **propagação de identidade da aplicação para o EndUserSecurityContext**.
