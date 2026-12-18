# Segundo Parcial Angular

Proyecto de práctica con Angular 22 (IEVN-1001).

## Desarrollo con Docker

```bash
docker compose up -d
# http://localhost:4200

docker compose logs -f app   # logs
docker compose down          # detener
```

La primera vez instala dependencias automáticamente dentro del contenedor (`node:24`).

## Desarrollo sin Docker

```bash
npm install
ng serve
```
