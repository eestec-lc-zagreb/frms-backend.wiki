## Upute za instalaciju (Linux)

#### IntelliJ IDEA
* Preuzeti IDEA ultimate ili community paket s web mjesta: https://www.jetbrains.com/idea/download/
* Raspakirati ga i premjestiti u `/opt` direktorij
* Pokrenuti `bin/idea.sh`

##### Dodatne konfiguracije IntelliJ IDEA alata
###### Brisanje *Created by* dijela pri kreiranju novog razreda, sučelja, enumeracije...
* Otići na: `File -> Settings -> Editor -> File and code templates -> Class/Interface/Enum`
* Umjesto #parse("File Header.java") ostaviti prazan redak

###### Postaviti *wildcard* `*` za importe i statičke importe na 999
* Otići na: `File -> Settings -> Editor -> Code style -> Java -> Imports (tab)`
* Postaviti `Class count to use import with *` na 999
* Postaviti `Names count to use static import with *` na 999

#### PostgreSQL (Klasična instalacija i instalacija u Dockeru)

##### Instalacija u Dockeru
(Preporučena) instalacija je pokretanje iz Docker kontejnera, ali za to prvo treba instalirati docker sa `sudo apt install docker`:
Nakon toga pokrenuti ovu naredbu:

    docker run --name postgres955 -p 5432:5432 -e POSTGRES_PASSWORD=postgres -d postgres:9.5.5

Time se kreira Docker kontejner imena postgres955 izložen na portu 5432 i svaki put kad ga se želi pokrenuti ili zaustaviti obave se naredbe:

    sudo docker start postgres955
    sudo docker stop postgres955

Ako želite koristiti docker bez `sudo`, to se može napraviti naredbom: `sudo chmod -a -G docker <vaš_username>`. Nakon prvog idućeg logina u sustav vidjet ćete promjene.

##### Klasična instalacija (ne preporučam, ali nije problem, ako se netko ne želi zezati s Dockerom)

Preuzeti iz repozitorija (Ubuntu):

    sudo apt update
    sudo apt upgrade
    sudo apt install postgresql-9.4


#### pgAdmin
Grafički klijent za manipuliranje PostgreSQL bazama podataka. Preuzeti iz repozitorija naredbom:

    sudo apt install pgadmin3

Postoji i verzija 4, ima web i desktop sučelje, ali jako je nestabilna - na svaki složeniji upit zna uzeti i do 2 GB RAM-a.

#### Flyway
Alat za terminal za obavljanje migracija baze podataka.
Može se preuzeti s poveznice: https://flywaydb.org/getstarted/download

Nakon preuzimanja raspakirati sadržaj arhive te ga kopirati u **dva** direktorija pod nazivima: **frmsbackend** i **frmsbackendutest**