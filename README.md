# Documentação FreeFireApi

**URL BASE**

```bash
https://freefireapi.vercel.app/api/
```

## Autenticação

- Todas as requisições exigem uma API Key.

```bash
Authorization: FFAPI-xxxxxx
```

<hr>

## Endpoints

### 1. `/token`

**Método:** `GET` <br>
**Paramêtros:** `region` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "server_url": "...",
  "server_name": "Brasil",
  "server_lang": "pt-br",
  "region": "BR",
  "access_token": "...",
  "token": "...",
  "expiry_time": "2026-03-31T00:44:01.000Z",
  "expiry_local": "2026-03-30T21:44:01.000Z"
}
```

### 2. `/token-info`

**Método:** `GET` <br>
**Paramêtros:** `token` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "data": {
    "accountId": 0123456789,
    "region": "BR",
    "nickname": "KAUEDEV⁰ᵂᴷᴸᶻ",
    "createdAt": 1111111111,
    "level": 2,
    "exp": 48,
    "notiRegion": "BR",
    "regionName": "US",
    "returnAt": 1111111111,
    "inspected": { Informações completas do token... },
    "token_bearer": "...",
    "region": { Informações completas da região... }
  }
}

```

### 3. `/inspect-token`

**Método:** `GET` <br>
**Paramêtros:** `token` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "data": {
    "token": "...",
    "open_id": "...",
    "login_type": "Mobile",
    "platform": {
      "id": 4,
      "name": "Convidado"
    },
    "lifecycle": { Informações completas sobre a vida útil do token }
  }
}
```

### 4. `/exchange-token`

**Método:** `GET` <br>
**Paramêtros:** `token` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "data": {
    "nickname": "KAUEDEV⁰ᵂᴷᴸᶻ",
    "account_id": 123456789,
    "inspected": { Informações do token... }
  },
  "region": { Informações da região },
  "token": "...",
  "expires_at": "2026-03-31T00:51:39.000Z"
}
```

### 5. `/player`

**Método:** `GET` <br>
**Paramêtros:** `id` e `region` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "data": {
    "basicInfo": {
      "accountId": "123456789",
      "accountType": 1,
      "nickname": "KAUEDEVX",
      "region": "BR",
      "level": 62,
      "exp": 1190421,
      "createAt": "111111111",
      ... Outros Items
    },
    "profileInfo": {
      "avatarId": 102000051,
      "skinColor": 50,
      "clothes": [...],
      "pvePrimaryWeapon": true,
      "unlockTime": 1734589409
    },
    "historyEpInfo": [.. 68 Items ..],
    "clanBasicInfo": {},
    "petInfo": {.. 6 Items ..},
    "socialInfo": {.. 7 Items ..},
  }
}
```

### 6. `/search-player`

**Método:** `GET` <br>
**Paramêtros:** `nickname` e `region` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "data": [
    {
      "accountId": "1111111111",
      "nickname": "ＫＡＵＥ Ｍ",
      "region": "BR",
      "level": 67,
      "exp": 2258617,
      "bannerId": 901000115,
      "avatarId": 902000125,
      "lastLoginAt": 1737842961
    },
    {
      "accountId": "1111111111",
      "nickname": "KAUE ×͜×",
      "region": "BR",
      "level": 3,
      "exp": 362,
      "bannerId": 901000329,
      "avatarId": 902000360,
      "lastLoginAt": 1611107659
    },
    ....
  ]
}
```

### 7. `/check-ban`

**Método:** `GET` <br>
**Paramêtros:** `id` e `region` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "data": {
    "account_id": "123456789",
    "is_banned": false,
    "period": null,
    "nickname": "KAUEDEVX",
    "level": 62,
    "last_login_at": 1758266891,
    "liked": 8914,
    "created_at": 1571008775,
    "credibility": 100
  }
}
```

### 8. `/banners`

**Método:** `GET` <br>
**Paramêtros:** `region` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "data": {
    "announcements": [
      {
        "language": "default",
        "title": "Resgate código aqui",
        "linkUrl": "https://reward.ff.garena.com/pt?access_token=<GARENA_TOKEN>",
        "region": "BR",
        "id": 100147,
        "showGoto": true
      },
      ...
    ],
   "splash_info": [
      {
        "id": 46210,
        "title": "[DAU] Golden Dice QN145 2",
        "startTime": 1774839600,
        "endTime": 1774925999,
        "linkUrl": "....",
        "start_date": "30/03/2026 03:00:00",
        "end_date": "31/03/2026 02:59:59"
      },
      ...
   ]
  }
}
```

### 9. `/send-gift`

**Método:** `POST` <br>
**Paramêtros:**

```json
{
  "token": "...",
  "itemId": 1,
  "quantity": 1,
  "playerIds": [ PLAYER_ID ],
  "message": "Enviado Pelo X" // opcional
}
```

**Exemplo de resposta:**

```json
{
  "success": true,
  "sentAt": "2026-03-30T17:22:39.569Z",
  "message": "Gift sent successfully"
}
```

### 10. `/grant-token`

**Método:** `GET` <br>
**Paramêtros:** `uid` e `password` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "token": "access_token...",
  "open_id": "open_id...",
  "refresh_token": "refresh_token...",
  "platform": "PLATFORM_TYPE",
  "expiry_time": 1000000000
}
```
### 11. `/check-airdrop`

**Método:** `GET` <br>
**Paramêtros:** `token` <br>
**Exemplo de resposta:**

```json
{
  "success": true,
  "data": {
    "airdropId": "641",
    "createTime": 1780338585,
    "endTime": 1780568585,
    "name": "Special Airdrop 172",
    "icon": "https://lh3.googleusercontent.com/jHnf_3-yMox_Tub_oLKQ7OuOi8Iahf1f4rdu-etZ2hmzUOekY84znct-c8hksxhD15PYNk4dMH2ZdVY3uxm7Gw",
    "price": "R$ 0,90",
    "expiresIn": "63h 28m 23s"
  }
}
```
