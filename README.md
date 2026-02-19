# feuille_de_route_nest_prisma
Feuille de route pour lancement d'un projet nest+prisma

# Feuille de route (NestJS + Prisma ORM v7 + MySQL/WAMP)

Objectif : partir de zéro et obtenir une API REST Nest structurée (**Controller → Service → Repository → BDD**), avec **DTO + validation**, **migrations Prisma**, et **erreurs HTTP propres**.

> Cette feuille de route correspond au setup Prisma v7 qu’on a utilisé :
> - Prisma CLI via `prisma.config.ts`
> - `schema.prisma` sans `url`
> - Prisma Client **avec driver adapter** (MySQL/MariaDB) au runtime

---

## Prérequis

- Node.js récent (idéalement 20+)
- NPM
- MySQL (WAMP) qui tourne
- phpMyAdmin (pratique pour créer la base)

---

## 1) Créer le projet Nest

### 1.1 Se placer dans le dossier

```powershell
cd C:\wamp64\www\TypeScript\mon_projet
```

### 1.2 Générer le projet

```powershell
npx -y @nestjs/cli new app --directory . --package-manager npm --skip-git
```

Pourquoi : `npx` exécute le CLI Nest sans installation globale.

### 1.3 Démarrer

```powershell
npm run start:dev
```

Check : `http://localhost:3000/` doit répondre.

---

## 2) Générer une ressource REST CRUD

```powershell
npx nest g resource products --no-spec
```

Choix :
- Transport : **REST API**
- CRUD : **Yes**

Check :
```powershell
irm http://localhost:3000/products
```
→ ne doit pas être 404.

---

## 3) Activer la validation DTO (globalement)

### 3.1 Installer

```powershell
npm i class-validator class-transformer
```

### 3.2 Activer ValidationPipe

Dans `src/main.ts`, activer :
- `whitelist: true`
- `forbidNonWhitelisted: true`
- `transform: true`

```typescript
app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );
```

Check :
- un champ inconnu dans le JSON → 400
- un type invalide → 400

---

## 4) Installer Prisma + init

### 4.1 Installer

```powershell
npm i -D prisma
npm i @prisma/client
npm i dotenv
```

### 4.2 Init

```powershell
npx prisma init
```

### 4.3 Config `.env`

Dans `.env` :

```dotenv
DATABASE_URL="mysql://root:@localhost:3306/ts_nest_04"
```

- `root` = user
- `@localhost:3306` = host:port
- `/ts_nest_04` = nom de base

> Sur WAMP, le plus simple est de créer la base `ts_nest_04` dans phpMyAdmin avant de migrer.

---

## 5) Configurer Prisma Schema (MySQL) + modèle

Dans `prisma/schema.prisma` :

- generator (mode simple) :

```prisma
generator client {
  provider = "prisma-client-js"
}
```

- datasource (Prisma v7 : pas de `url` ici) :

```prisma
datasource db {
  provider = "mysql"
}
```

- Exemple de modèle :

```prisma
model Product {
  id         Int      @id @default(autoincrement())
  name       String
  priceCents Int
  stock      Int      @default(0)
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
}
```

---


## 6.a) Connecter un table existante

```powershell
npx prisma db pull
```

## 6.b) Créer les tables si inexistantes (migration)

```powershell
npx prisma migrate dev --name init
```

Check :
- `npx prisma studio` → table `Product` visible

---

## 7) Prisma ORM v7 (important) : adapter MySQL/MariaDB

Avec Prisma ORM v7, le `PrismaClient` doit être instancié avec :
- **un `adapter`**, OU
- un `accelerateUrl`

En local MySQL/WAMP, on utilise un adapter.

### 7.1 Installer l’adapter

```powershell
npm i @prisma/adapter-mariadb mariadb
```

### 7.2 Charger `.env` au runtime Nest

Dans `src/main.ts` :

```ts
import 'dotenv/config';
```

Pourquoi : Prisma CLI lit `.env` via `prisma.config.ts`, mais ton serveur Nest doit charger `.env` lui-même.

### 7.3 Créer PrismaModule + PrismaService

Commandes :

```powershell
npx nest g module prisma
npx nest g service prisma --no-spec
```

`src/prisma/prisma.module.ts` doit **exporter** `PrismaService`.

Exemple minimal de `PrismaService` (principe) :

- lire `process.env.DATABASE_URL`
- extraire host/port/user/password + database
- construire l’adapter MariaDB avec l’option `database`
- appeler `super({ adapter, log: [...] })`

> Symptôme typique si la base n’est pas “sélectionnée” : erreur MySQL 1046 « Aucune base n'a été sélectionnée ».

```typescript
import { Injectable, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';
import { PrismaMariaDb } from '@prisma/adapter-mariadb';

@Injectable()
export class PrismaService
    extends PrismaClient
    implements OnModuleInit, OnModuleDestroy
    {
        constructor() {
            const databaseUrl = process.env.DATABASE_URL;
            if(!databaseUrl) {
                throw new Error('DATABASE_URL manquant ou incorrect')
            }
            const url = new URL(databaseUrl);
            const schema = url.pathname.replace(/^\//, '');

            const adapter = new PrismaMariaDb(
                {
                    host: url.hostname,
                    port: Number(url.port || 3306),
                    user: decodeURIComponent(url.username),
                    password: decodeURIComponent(url.password),
                    connectionLimit: 5,
                },
                { database: schema },
            );

            super({ adapter,
                log: ['query', 'info', 'warn', 'error'], // Debug, visualisation SQL
             });
        }
        async onModuleInit() {
            await this.$connect();
        }

        async onModuleDestroy() {
            await this.$disconnect();
        }
    }#
```

---

## 8) Pattern Repository (recommandé)

### 8.1 Repository

Créer `src/products/products.repository.ts` :
- `create`
- `findAll`
- `findById`
- `updateById`
- `deleteById`

Le repository est la **seule couche** qui parle à Prisma.

### 8.2 Module

Dans `ProductsModule` :
- `imports: [PrismaModule]`
- `providers: [ProductsService, ProductsRepository]`

### 8.3 Service

Dans `ProductsService` :
- appeler le repository
- lever `NotFoundException` quand `findById` retourne `null`

---

## 9) Mapper les erreurs Prisma → HTTP (ex: 404)

Cas classique : `update/delete` sur un id inexistant.

Prisma renvoie souvent une erreur connue (ex: `P2025`).
Côté API REST, on veut :
- `PATCH /products/9999` → 404
- `DELETE /products/9999` → 404

Approche simple : `try/catch` dans le service et conversion en `NotFoundException`.

---

## 10) Checklist de tests endpoints (minimum vital)

### 10.1 Création

```powershell
irm -Method Post http://localhost:3000/products -ContentType application/json -Body '{"name":"Clavier","priceCents":4999,"stock":10}'
```

### 10.2 Liste

```powershell
irm http://localhost:3000/products
```

### 10.3 Get by id

```powershell
irm http://localhost:3000/products/1
irm http://localhost:3000/products/9999   # 404 attendu
```

### 10.4 Update / Delete (404 attendu si id inexistant)

```powershell
irm -Method Patch http://localhost:3000/products/9999 -ContentType application/json -Body '{"stock":10}'
irm -Method Delete http://localhost:3000/products/9999
```

### 10.5 Validation DTO (400 attendu)

Champ en trop :

```powershell
irm -Method Post http://localhost:3000/products -ContentType application/json -Body '{"name":"X","priceCents":1,"stock":1,"hack":true}'
```

---

## Dépannage rapide

### « PrismaClient needs to be constructed with adapter… »
- Prisma v7 → il faut `super({ adapter })` (ou `accelerateUrl`).

### « Aucune base n'a été sélectionnée (1046) »
- Ton adapter n’a pas de database par défaut.
- Vérifie que tu passes bien l’option `database` à l’adapter, dérivée du `/nom_db` dans `DATABASE_URL`.

### `prisma db pull` échoue car DB vide
- Normal : `db pull` sert à introspecter une DB existante.
- En projet neuf : écrire le modèle + `migrate dev`.

---

## Conseils pour un vrai projet

Tu peux démarrer immédiatement.
Ensuite, au fil de l’eau :
- Auth (JWT) + Guards
- contraintes unique + 409 (doublons)
- pagination/tri
- ExceptionFilter Prisma global
- tests e2e
- `prisma migrate deploy` en prod
