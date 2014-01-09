# Vaatimukset

* Yksi kone kiinni verkkoon, laajennuksessa kone kiinni videotykkiin

## Tikplay (ensimmäinen implementaatio)

* RESTful API
* Tietokanta äänifiluista
* Äänifilucache

## Mediacenter (laajennus)

* Tikplay-kone kiinni kiltahuoneen videotykkiin
* Normaalisti näyttää selaimessa infoscreeniä
* `$ tikplay <video-url>`
    * Rippaa videon cacheen ja näyttää tykiltä
    * Jos esim. Twitch stream, avaa streamin tykille
* `$ tikplay <video-filu>`
    * Lähettää videon cacheen ja näyttää tykiltä
* Videocachen purge ~3 tunnin välein

# Hyödyt

* Keskitetty mediakeskus, toistaa musiikkia ja videota

# Haitat

* Tajuttomasti työtä
* Jos videoita ei filtteröidä "jollain periaatteella", tykiltä saattaa tulla ties millaista kuraa