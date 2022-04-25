# Start database, Skriv følgende i en powershell terminal fra den øverste mappe (husk docker desktop skal køre):

$password = "TilJuleBalINisseLand10000"

$database = "ProjectBankDB"

docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=$password" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2019-latest

(Hvis man har en M1 chip (aka. Isa)):
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=$password" -p 1433:1433 -d mcr.microsoft.com/azure-sql-edge

$connectionString = "Server=localhost;Database=$database;User Id=sa;Password=$password;Trusted_Connection=False;Encrypt=False"

cd ./Server

dotnet user-secrets set "ConnectionStrings:ProjectBankDB" "$connectionString"

cd ../Infrastructure

dotnet user-secrets set "ConnectionStrings:ProjectBankDB" "$connectionString"

# Lav en migration sådan (I Infrastrucure mappen):

Sørg for at ef toolet er installeret: dotnet tool install --global dotnet-ef

dotnet ef migrations add {MIGRATION_NAME} -s . --context ProjectBankContext

dotnet ef database update -s . --context ProjectBankContext

# Check DBen ud i Azure Data studio:

Tryk "new connection"

Udfyld sådan:![](https://i.imgur.com/XNcs4Fo.png)