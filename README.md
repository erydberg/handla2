# handla2

Inköpslistor för familjen. Spring Boot + Thymeleaf + MySQL.

## Köra med Docker

Färdiga images (arm64 och amd64) publiceras på `ghcr.io/erydberg/handla2`.

```sh
cp .env.example .env    # fyll i lösenord och nyckel, se kommentarerna i filen
docker compose up -d
```

Appen svarar sedan på http://localhost:8100.

Första gången (tom databas) skapas användaren **admin** med lösenordet
**admin**. Logga in och byt lösenordet direkt.

`MYSQL_*` och `DATABASE_*` används av MySQL bara första gången volymen
`handla2-mysql-data` skapas. Om du byter lösenord i `.env` efteråt måste du
också byta det i databasen.

Lämnas `HANDLA_REMEMBER_ME_KEY` tom slumpas en ny nyckel vid varje start, och
alla "kom ihåg mig"-inloggningar försvinner när appen startas om.

Imagens tagg i `docker-compose.yml` motsvarar versionen i `pom.xml`. Byt
taggen när en ny version har byggts.

## Utveckling

```sh
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev   # H2 i minnet, port 8888
./mvnw verify                                           # tester
```

Vid push till `master` bygger GitHub Actions och publicerar en ny image med Jib.
