# Peruskäyttöjärjestelmän asennus
Käyttöjärjestelmänä on Debian 10.2. Asennus tehdtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | postgres |
| Network | firma.intra |
| Super User | root |
| Super User password | Q2werty |
| User Full Name | artturi heikkilä |
| User Name | artturih |
| User password | Q2werty |
| Desktop Environment | KDE Plasma |

## VMWare Tools
VMWare Tools -asennus ei onnistu 10.2 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin Open VM Tools.

```
apt-get update
apt-get install open-vm-tools
```
# EDB PostgreSQL
Koneeseen asennettiin PostgreSQL versio 11 jakelun virallisesta repositoriosta.

```
apt-get update
apt-get install postgresql-11
```

```
apt-get install curl ca-certificates gnupg
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
```
pgAdmin 4:n asennus Debian 10 versioon


```
nano /etc/apt/sources.list.d/pgdg.list
deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main
```
tehdään repositorio kansio


```
apt-get update
apt-get install pgadmin4  pgadmin4-apache2
```
ladataan ja päivitetään pgAdmin4 ja apache2
nyt pääset pgAdmin4 sivuille joko 
http://SERVER_IP/pgadmin4 tai http://localhost/pgadmin4
vielä tarvitsee configuroida salasana


```
sudo su - postgres
psql -c "alter user postgres with password 'Q2werty'" 
ALTER ROLE
```
nyt salasana on tehty ja pystyt tekemään pgAdmin4 serverin