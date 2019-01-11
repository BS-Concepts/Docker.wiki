Das Image lässt sich aus den Repositories auf Docker Hub beziehen.

Hier die Links zu den offiziellen Microsoft-Repositories zu [Dynamics NAV](https://hub.docker.com/r/microsoft/dynamics-nav) sowie [Business Central](https://hub.docker.com/r/microsoft/bconprem) in der OnPremise Variante

Die Imagebenennung erfolgt nach folgendem Muster:

Dynamics NAV Images:

microsoft/dynamics-nav:<Version><-cu><-Country>

Gültige Eingaben für <Version> sind 2016, 2017 und 2018

Gültige Eingaben für <cu> sind rtm, cu1, cu2, cu3,... (bei weglassen wird das neueste verwendet)

Gültige Eingaben für <country> sind dk, de, fr, gb, na, ... (bei weglassen wird w1 verwendet)


Beispiele:

* microsoft/dynamics-nav:2017 gibt die aktuelle cu Version von NAV 2017 in der w1 Lokalisation
* microsoft/dynamics-nav:2018 gibt die aktuelle cu Version von NAV 2018 in der w1 Lokalisation
* microsoft/dynamics-nav:2016-cu18 gibt die cu18 Version von NAV 2016 in der w1 Lokalisation
* microsoft/dynamics-nav:2017-de gibt die aktuelle cu Version von NAV 2017 in der deutschen Lokalisation

Business Central Images (Onpremise Variante):

mcr.microsoft.com/businesscentral/onprem:<buildversion><-country><-ltsc>

Informationen zur buildversion

Eingaben für <-country> sind at, au, be, ch, cz, de,... (bei weglassen wird w1 verwendet)

Eingaben für <-ltsc> sind ltsc2016 und ltsc2019 (bei weglassen wird ltsc2016 verwendet)

ltsc gibt an auf welchem Betriebssystem der Container basieren wird.
2016 basiert auf Windows Server Core ltsc2016 und 2019 basiert auf Windows Server Core ltsc2019

Weitere Informationen gibt es in folgendem [Blog](https://blogs.msdn.microsoft.com/freddyk/2018/12/05/business-central-build-numbers/)