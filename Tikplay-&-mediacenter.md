# Tikplay (ensimmäinen implementaatio)

* RESTful API
* Tietokanta äänifiluista
* Äänifilucache

# Mediacenter (laajennus)

* Tikplay-kone kiinni kiltahuoneen videotykkiin
* Normaalisti näyttää selaimessa infoscreeniä
* `$ tikplay <video-url>`
    * Rippaa videon cacheen ja näyttää tykiltä
    * Jos esim. Twitch stream, avaa streamin tykille
* `$ tikplay <video-filu>`
    * Lähettää videon cacheen ja näyttää tykiltä
* Videocachen purge ~3 tunnin välein