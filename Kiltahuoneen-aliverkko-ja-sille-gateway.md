# Vaatimukset
* Yksi tietokone
* Käyttiksenä OpenWRT
    - Toinen vaihtoehto esim normi debian ja iptables, jonka jälkeen koneella voi sit ajaa helposti muitakin palveluita.
* Palomuurisäännöt kekkoselle gateway-koneelle
* Tarpeeksi iso kytkin

# Hyödyt
1. Voidaan säätää aliverkossa niin paljon kuin halutaan ilman, että kiusataan niksulan / lafkan ylläpitoa
2. Aliverkon valvonta ja AC on meillä (tietokillalla)
    * Nagios valvoo -> Statistiikkapornoa
3. Puppetmaster gatewaylle??
    * Nopea koneiden deployaus

# Haitat
1. Aktiivinen valvonta ja fiksailu
    * Lisää työtaakkaa meille (???)
2. Single point of failure
    * Jos gateway hajoaa, kaikki koneet alhaalla. Jos säätäjät ovat lomalla, voi kestää pitkäänkin.