## Переменные окружения

Имеются следующие переменные окружения (обязательные отмечены звёздочкой):

- *`KEYCLOAK_ENABLE` - Включена ли аутентификация через OIDC (default: 0). Разрешённые значения: `1`, `true`, `yes`.
- *`KEYCLOAK_JWT_LEEWAY` - Задаёт допустимое отклонение времени в секундах.
- *`KEYCLOAK_CLIENT_ID` - Идентификатор клиента в keycloak.
- *`KEYCLOAK_REALM` - Название realm.
- *`KEYCLOAK_URL` - Базовый URL к Keycloak.
- `KEYCLOAK_JWKS_URL` - Адрес конечной точки, где размещён набор открытых ключей (JWKS). Эти ключи используются для проверки подписей JWT, которые выдаёт сервер авторизации. По умолчанию формируется как `"{KEYCLOAK_URL}/realms/{KEYCLOAK_REALM}/protocol/openid-connect/certs"`
- `KEYCLOAK_ISSUER` - Сущность, которая создаёт и подписывает токены. (default: `None`)
- `KEYCLOAK_AUDIENCE` - Список получателей токена. (default: `KEYCLOAK_CLIENT_ID`)
- `KEYCLOAK_USER_ID_FIELD` - Поле в БД, по которому будет найден пользователь. (default: `username`)
- `KEYCLOAK_USER_ID_CLAIM` - Ключ в токене, значение которого будет использоваться для поиска в БД по полю `KEYCLOAK_USER_ID_FIELD`. (default: `preferred_username`)


## Пример настройки

- Ecstasy URL - https://ecstasy.loc
- Keycloak URL - https://keycloak.loc
- Realm - clients
- ClientID - django-test

Переходим в клиента `django-test`:
1. `Settings -> Access settings -> Valid redirect URIs` устанавливаем значение `https://ecstasy.loc/account/login`
2. `Settings -> Access settings -> Web origins` устанавливаем значение `https://ecstasy.loc`
3. `Settings -> Capability config -> Client authentication` - выключаем.
4. `Settings -> Capability config -> Authentication flow` устанавливаем галочки в `Standard flow`, `Direct access grants`.
5. `Settings -> Capability config -> PKCE Method` - выбираем `S256`.
6. `Clients -> Client scopes -> ${ClientID}-dedicated -> Mapper` - создайте `Audience Mapper` и убедитесь, что это `Included Client Audience` ваше `client_id`. И включите `Add to access token`.
7. `Advanced -> Fine Grain OpenID Connect Configuration -> User Info Signed Response Algorithm` выбрать значение RS256.
8. `Advanced -> Fine Grain OpenID Connect Configuration -> Request Object Signature Algorithm` выбрать значение RS256.

<img width="907" height="626" alt="image" src="https://github.com/user-attachments/assets/342152ed-da35-48d3-8461-5e107d1df5a1" />

<img width="790" height="328" alt="image" src="https://github.com/user-attachments/assets/270d65bd-d67e-4eb2-8df2-ef63ea6f662c" />

<img width="794" height="594" alt="image" src="https://github.com/user-attachments/assets/928e11c6-4116-4294-86c1-42e00ddde729" />

Payload access токена будет выглядеть следующим образом:

```json
{
  "exp": 1763383461,
  "iat": 1763383161,
  "auth_time": 1763377682,
  "jti": "onrtac:79a215a2-8604-0aca-0836-9de3732c903f",
  "iss": "https://keycloak.loc/realms/clients",
  "aud": [
    "django-test",
    "account"
  ],
  "sub": "21c1df43-f1f6-4227-9634-4131ca849175",
  "typ": "Bearer",
  "azp": "django-test",
  "sid": "cb581adb-03ff-4192-acd3-a04e64d32337",
  "acr": "0",
  "realm_access": {
    "roles": [
      "default-roles-clients",
      "offline_access",
      "uma_authorization"
    ]
  },
  "resource_access": {
    "account": {
      "roles": [
        "manage-account",
        "manage-account-links",
        "view-profile"
      ]
    }
  },
  "scope": "profile email",
  "email_verified": true,
  "name": "Иван Иванов",
  "preferred_username": "ivan",
  "locale": "ru",
  "given_name": "Иван",
  "family_name": "Иванов",
  "email": "ivan@mail.ru"
}
```

Нас интересуют ключи:
- `"iss": "https://keycloak.loc/realms/clients"` - это будет `KEYCLOAK_ISSUER`.
- `"aud": ["django-test", "account"]` - первое значение будет `KEYCLOAK_AUDIENCE`.
- `"preferred_username": "ivan"` - ключ, где находится username пользователя - `KEYCLOAK_USER_ID_CLAIM`.


Теперь указываем переменные окружения:
```env
KEYCLOAK_ENABLE=1
KEYCLOAK_JWT_LEEWAY=5  # Чтобы был небольшой запас времени
KEYCLOAK_CLIENT_ID=django-test
KEYCLOAK_REALM=clients
KEYCLOAK_URL=https://keycloak.loc
KEYCLOAK_JWKS_URL=https://keycloak.loc/realms/clients/protocol/openid-connect/certs
KEYCLOAK_ISSUER=https://keycloak.loc/realms/clients
KEYCLOAK_AUDIENCE=django-test
KEYCLOAK_USER_ID_FIELD=username
KEYCLOAK_USER_ID_CLAIM=preferred_username
```

Теперь при входе в ecstasy будет кнопка `Войти через OIDC`.
> [!NOTE]
> Если не появилась, то нажмите на гаечный ключ под кнопкой входа, чтобы перезапросить данные для входа.