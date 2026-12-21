---
published: false
---

# NUTZUNGSBEDINGUNGEN — AR PD METER

*{{client_trade_name}} — {{website_url}}* </br> *Bedingungen von {{client_legal_name}}, die vor der Messung angezeigt werden — erstellt aus der Spaarkly-Vorlage «Client ARShades Integration Terms — AR PD Meter» v{{template_version}} vom {{generated_date}}*

<!-- ============================================================
  MODELLO SPAARKLY — QUESTO FILE NON È UN DOCUMENTO IN VIGORE.
  È il testo white-label mostrato e ACCETTATO nel modulo consenso
  ARShades a nome del Cliente, PRIMA della misurazione AR PD Meter
  (istanze servite dalla collezione Firestore ARS_TermsAndCond).
  Documento AUTOSUFFICIENTE e INDIPENDENTE: non rinvia né incorpora
  i Termini dei Servizi VTO, anche quando il Cliente li usa. Le
  soluzioni VTO hanno un template separato (../client-terms-template/).
  Variabili {{…}} da compilare (v. ../client-terms-template/schema.json);
  i blocchi {{#flag}}…{{/flag}} sono inclusi solo se il flag è attivo.
  I blocchi [CORE] non sono modificabili dal Cliente.
  L'istanza generata deve essere rivista dal consulente legale del
  Cliente prima della pubblicazione.
  ============================================================ -->

<!-- BLOCK ruoli [CORE] -->
## Wer was bereitstellt

**«{{client_trade_name}}»**, **„wir"** oder **„unser"** bezeichnet {{client_legal_name}} mit Sitz in {{client_registered_office}} ({{client_country}}), {{client_vat}}, die {{website_url}} betreibt und das kommerzielle Erlebnis anbietet.

**„Spaarkly"** bezeichnet Spaarkly s.r.l. (P. IVA IT02077620769), die **AR PD Meter**, die nachstehend beschriebene ARShades-Funktion, entwickelt und bereitstellt und **Verantwortlicher** für die von dieser Funktion verarbeiteten personenbezogenen Daten ist. Spaarkly ist nicht der Verkäufer der dargestellten Produkte, betreibt keinen Marktplatz und ist weder Optiker noch Optometrist oder sonstiger Anbieter augenoptischer Leistungen.

Diese Bedingungen („AR PD Meter-Bedingungen") werden dem Nutzer zusammen mit der [ARShades-Datenschutzerklärung](https://spaarkly-srl.github.io/ARS_legal/privacy-policy/de/) vor dem Start der Messung angezeigt. Wenn der Nutzer „Starten" auswählt, akzeptiert er sie. Der Browser verwaltet die Berechtigung für den Kamerazugriff gesondert. Der Nutzer kann die Messung beenden, indem er sie schließt oder die Berechtigung für den Kamerazugriff widerruft.
<!-- /BLOCK ruoli -->

<!-- BLOCK cos-e [CORE] -->
## Was ist AR PD Meter

**AR PD Meter** liefert eine **Schätzung des Pupillenabstands (PD)** des Nutzers unter Verwendung der Kamera des Geräts und der Erkennung der Gesichts-Landmarks. Es handelt sich um eine **vorläufige digitale Schätzung**, die zur Unterstützung der Brillenauswahl während des Kauferlebnisses angeboten wird: Es ist **kein Medizinprodukt**, verfolgt keine medizinischen, klinischen oder diagnostischen Zwecke und **ersetzt keine von einer qualifizierten Fachkraft für Augenoptik durchgeführte Messung** (wie einem Optiker, einem Optometristen oder einem Augenarzt). Die Genauigkeit kann durch Beleuchtung, Kameraqualität, Abstand, Winkel, Position des Gesichts und Bewegungen beeinflusst werden.
<!-- /BLOCK cos-e -->

<!-- BLOCK trattamento-dati [CORE] -->
## Datenverarbeitung

AR PD Meter berechnet den Pupillenabstand auf dem Gerät des Nutzers, mit oder ohne Karte. Die Kamerabilder und die daraus ermittelten Gesichtspunkte bleiben auf dem Gerät.

Spaarkly zählt jede Messung für die Lizenz des Kunden. Die Zählung kann einen aus der IP-Adresse abgeleiteten Code enthalten. Zusammen mit der Zählung erhält Spaarkly das Ergebnis und die technischen Sitzungsdaten, um die Qualität des Dienstes zu prüfen. Diese Daten enthalten weder den Namen noch die Kontaktdaten des Nutzers. Der Nutzer kann separat eine Bewertung senden, die der Zählung der Messung zugeordnet wird.

Die Gesichtspunkte werden ausschließlich zur Berechnung der Messung ermittelt. AR PD Meter verwendet diese Daten weder zur Wiedererkennung noch zur Identifizierung des Nutzers und erstellt oder speichert keine biometrischen Gesichtsvorlagen. Die vollständigen Einzelheiten finden sich in der [ARShades-Datenschutzerklärung](https://spaarkly-srl.github.io/ARS_legal/privacy-policy/de/), für die Spaarkly der Verantwortliche ist.
<!-- /BLOCK trattamento-dati -->

<!-- BLOCK eta [CORE] -->
## Alter

AR PD Meter richtet sich an Nutzer, die **mindestens 18 Jahre** alt sind. Ein Nutzer unter 18 Jahren darf es nur mit der Einwilligung und unter der Aufsicht eines Elternteils oder gesetzlichen Vormunds nutzen.
<!-- /BLOCK eta -->

<!-- BLOCK uso-vendita [CLIENT] -->
## Verwendung in unserem Verkaufsprozess

{{#prescription_sales_enabled}}Die AR PD Meter-Schätzung ist für uns nur ein **vorläufiges Hilfsdatum** und **wird niemals als endgültiges Maß** für die Anfertigung von Korrektionsgläsern verwendet: Vor der Herstellung einer Korrektionsbrille werden der Pupillenabstand und die übrigen erforderlichen Parameter von einer qualifizierten Fachkraft für Augenoptik gemäß unserem Verkaufsprozess und den anwendbaren Vorschriften überprüft oder bestätigt. Die Verantwortung für diese Überprüfung liegt bei uns, nicht bei Spaarkly.{{/prescription_sales_enabled}}{{^prescription_sales_enabled}}Wir verkaufen keine Korrektionsgläser über {{website_url}}: Die AR PD Meter-Schätzung wird ausschließlich zur Unterstützung der Auswahl von Fassungen und Brillen ohne Korrektion verwendet.{{/prescription_sales_enabled}}
<!-- /BLOCK uso-vendita -->

<!-- BLOCK privacy [CORE] -->
## Datenschutz

Für die von AR PD Meter durchgeführte Verarbeitung — wie oben beschrieben — ist **Spaarkly s.r.l. der Verantwortliche**: Es gilt die [ARShades-Datenschutzerklärung](https://spaarkly-srl.github.io/ARS_legal/privacy-policy/de/) (Kontakt: privacy@spaarkly.com), die zusammen mit diesen AR PD Meter-Bedingungen angezeigt wird. Wir haben weder Zugriff auf die von AR PD Meter verarbeiteten Daten noch auf deren Verarbeitung: Wir erhalten von Spaarkly ausschließlich aggregierte und anonymisierte Daten; deshalb bleibt Spaarkly der Verantwortliche.

Für die Verarbeitungen, die wir als Verantwortliche durchführen — Konten, Bestellungen, Kundenbetreuung und jede andere mit {{website_url}} verbundene Verarbeitung — gilt unsere [Datenschutzerklärung]({{client_privacy_url}}).
<!-- /BLOCK privacy -->

<!-- BLOCK ip [CORE] -->
## Geistiges Eigentum

AR PD Meter — Software, Algorithmen und Schnittstellen — sowie die zugehörigen Rechte des geistigen Eigentums stehen und verbleiben im Eigentum von **Spaarkly oder seinen Lizenzgebern**. Dem Nutzer wird kein Eigentumsrecht übertragen; untersagt sind das Reverse Engineering (soweit nicht durch zwingende Vorschriften gestattet) und jede unbefugte Nutzung der Funktion.
<!-- /BLOCK ip -->

<!-- BLOCK terzo-beneficiario [CORE] -->
## Spaarkly als begünstigter Dritter

Die Bestimmungen dieser AR PD Meter-Bedingungen betreffend die Technologie, die Art der Schätzung, die Datenverarbeitung, das geistige Eigentum sowie die damit verbundenen Ausschlüsse und Beschränkungen werden, im Interesse des Kunden, auch zugunsten von Spaarkly vereinbart, gemäß Artikel 1411 des italienischen Zivilgesetzbuchs, und Spaarkly kann sie unmittelbar gegenüber dem Nutzer geltend machen. Diese Klausel lässt die dem Nutzer durch zwingende Vorschriften zuerkannten Rechte unberührt.
<!-- /BLOCK terzo-beneficiario -->

<!-- BLOCK rapporto-documenti [CORE] -->
## Verhältnis zu den übrigen Dokumenten

Diese AR PD Meter-Bedingungen gelten ausschließlich für die Nutzung der AR PD Meter-Funktion. Käufe und jede sonstige Geschäftsbeziehung mit uns unterliegen weiterhin unseren [Allgemeinen Geschäftsbedingungen]({{client_terms_url}}), die auch das anwendbare Recht und den Gerichtsstand regeln. Für die Verarbeitung personenbezogener Daten, für die Spaarkly der Verantwortliche ist, gilt die [ARShades-Datenschutzerklärung](https://spaarkly-srl.github.io/ARS_legal/privacy-policy/de/). Nichts in diesen AR PD Meter-Bedingungen schließt die dem Nutzer durch zwingende Vorschriften zuerkannten Rechte, einschließlich der Verbraucherrechte, aus, beschränkt oder beeinträchtigt sie.
<!-- /BLOCK rapporto-documenti -->

<!-- BLOCK contatti [CLIENT] -->
## Kontakt

Bei Fragen zum Kauferlebnis: **{{support_email}}**.

Bei Fragen zu AR PD Meter: **legal@spaarkly.com**; zum Datenschutz von ARShades: **privacy@spaarkly.com**.
<!-- /BLOCK contatti -->

---

Wenn der Nutzer „Starten" auswählt, erklärt er, diese AR PD Meter-Bedingungen gelesen und verstanden zu haben, und akzeptiert sie.
