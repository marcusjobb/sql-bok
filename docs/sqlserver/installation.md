---
title: SQL Server — installation och verktyg
description: "SQL Server via Docker, Azure SQL eller lokal installation — och vilka verktyg som passar till vad."
parent: SQL Server
nav_order: 111
---

# Installation och verktyg

Tre varianter att välja mellan, men vi tar den enklaste vägen först: Docker. Resten kan vänta.

SQL Server finns i tre varianter som är relevanta för utveckling:

| Variant | Används till |
|---------|-------------|
| **SQL Server Developer** | Lokal utveckling — full funktionalitet, gratis för icke-produktion |
| **SQL Server Express** | Gratis, begränsat till 10 GB och inga SQL Agent-jobb |
| **Azure SQL Database** | Molnbaserad, hanterad — ingen serverinstallation |

## Docker — enklaste vägen

Det snabbaste sättet att köra SQL Server lokalt utan att installera det på maskinen.

```bash
# Hämta imagen (välj rätt plattform)
docker pull mcr.microsoft.com/mssql/server:2022-latest

# Starta en container
docker run -e "ACCEPT_EULA=Y" \
           -e "MSSQL_SA_PASSWORD=DittStarka!Lösenord" \
           -p 1433:1433 \
           --name sqlserver \
           -d mcr.microsoft.com/mssql/server:2022-latest
```

{: .note }
Lösenordet måste uppfylla SQL Servers policy: minst 8 tecken, versaler, gemener, siffror och specialtecken.

### Anslut med sqlcmd inuti containern

```bash
docker exec -it sqlserver /opt/mssql-tools18/bin/sqlcmd \
  -S localhost -U SA -P "DittStarka!Lösenord" -No
```

### docker-compose.yml

```yaml
services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "DittStarka!Lösenord"
    ports:
      - "1433:1433"
    volumes:
      - sqlserver_data:/var/opt/mssql

volumes:
  sqlserver_data:
```

## Lokal installation (Windows)

1. Ladda ner SQL Server Developer från [microsoft.com/sql-server](https://www.microsoft.com/sql-server)
2. Kör installationsprogrammet — välj "Basic" för snabbinstallation
3. Installera SSMS separat (se nedan)

## Azure SQL Database

Fullständig SQL Server i molnet — ingen server att hantera.

```bash
# Skapa med Azure CLI
az sql server create \
  --name myserver \
  --resource-group myRG \
  --location swedencentral \
  --admin-user sqladmin \
  --admin-password "DittStarka!Lösenord"

az sql db create \
  --resource-group myRG \
  --server myserver \
  --name mydb \
  --edition GeneralPurpose \
  --compute-model Serverless
```

Serverless-tier pausar automatiskt vid inaktivitet — billigt för dev/test.

## Verktyg

### SQL Server Management Studio (SSMS)

Det fullständiga GUI-verktyget för SQL Server. Bara Windows.

```
https://aka.ms/ssmsfullsetup
```

### Azure Data Studio

Lättare alternativ — fungerar på Mac, Windows och Linux. Bra för frågor och notebooks.

```
https://aka.ms/azuredatastudio
```

### DBeaver

Universellt databasverktyg som stödjer SQL Server, PostgreSQL, MySQL m.fl. i samma gränssnitt.

```bash
# Ubuntu
sudo snap install dbeaver-ce

# macOS
brew install --cask dbeaver-community
```

### sqlcmd

Kommandoradsverktyget — finns inbyggt i Docker-imagen och kan installeras separat.

```bash
# macOS
brew install sqlcmd

# Ubuntu
curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
sudo apt-get install mssql-tools18
```

## Anslutningssträng

```
Server=localhost,1433;Database=mydb;User Id=SA;Password=DittStarka!Lösenord;TrustServerCertificate=True;
```

`TrustServerCertificate=True` behövs för lokal Docker-installation utan korrekt certifikat.
