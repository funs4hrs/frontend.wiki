1. Https in production
    Https is niet toegepast omdat de server waarop het gehost wordt dan aangepast moet worden, hiervoor gaat te veel tijd in zitten om dit nog aan te passen.
2. Dependency check
    Een dependency check wordt uitgevoerd met [Snyk](http://prntscr.com/nxdg81). De foutmeldingen die hij bij backend aangeeft komen allemaal door Jackon, hiervoor is nog geen oplossing. Voor de frontend foutmeldingen is er een foutmelding bij NGX-Bootstrap, hiervoor is ook nog geen oplossing.
3. Latest releases
    Alle dependencies worden op latest version behouden.
4. CSRF protection
5. Prevent XSS Attacks
   Er zijn meerdere XSS attacks gedaan door OWASP ZAP, er zijn ~450 verschillende XSS attacks uitgevoerd op de applicatie en te zien in [deze foto](https://media.discordapp.net/attachments/376839528067104768/584477975098163241/unknown.png) dat elke attack gefaald was dus de applicatie is goed beschermd.
6. OpenID for OAuth2 login
   Wegens ervaring met OAuth2 en tijdsgebrek is er voor gekozen om geen OAuth2 authenticatie toe te voegen in de applicatie. Vorig semester waren we tijdens proftaak 4 weken bezig op OAuth2 op te zetten.
7. Password hashing
   Omdat er geen OAuth2 wordt gebruikt binnen de applicatie wordt er wel gebruik gemaakt van Password hashing. Het was zeer eenvoudig toe te voegen via node-forge
8. Store Secrets Securely
   Gezien de wachtwoorden voor de database in de application.properties staan zijn deze niet variabel. Omdat ze niet variabel zijn kunnen we de wachtwoorden nergens anders neerzetten dan daar.
9. Spider attack and Active Scan protection
   In [deze foto](https://media.discordapp.net/attachments/376839528067104768/584477975098163241/unknown.png) is het resultaat te zien van ZAP attacks voor spider, active scan, XSS, SQL injections en nog vele andere vulnerabilities, deze tests zijn allemaal geslaagd.
10. Security Team Code Review
   Via LGTM.com wordt er automatische code reviews gedaan. Zo kunnen we de code qualiteit zien maar ook als er ergens problemen zijn krijgen we dit ook gelijk te zien.