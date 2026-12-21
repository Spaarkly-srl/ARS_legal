---
published: false
---

# Client ARShades Integration Terms — AR PD Meter (v0.3.0)

Template white-label **AR PD Meter stand-alone**, parte del sistema *Client ARShades Integration Terms*. È il documento mostrato e **accettato nel modulo consenso ARShades a nome del Cliente, prima della misurazione** AR PD Meter.

**Documento autosufficiente e indipendente.** Non rinvia né incorpora i Termini dei Servizi VTO ([`client-terms-template/`](../client-terms-template/)), **anche quando il Cliente usa entrambe le soluzioni** (decisione 2026-07-10): AR PD Meter, quando è stand-alone, non deve trascinarsi la casistica VTO. Rispecchia la separazione canonica tra [terms/](../terms/it.md) e [terms-ar-pd-meter/](../terms-ar-pd-meter/it.md).

## Output

- [full/it.md](full/it.md) — il testo accettato nel modulo consenso prima della misurazione.
- [short-clause/it.md](short-clause/it.md) — articolo AR PD Meter da incollare nel corpo dei T&C del Cliente long-term.

## Tooling condiviso

Schema dei parametri e intake-checklist sono **in comune** col template Servizi VTO:

- Variabili: [`../client-terms-template/schema.json`](../client-terms-template/schema.json) — questo template usa `ar_pd_enabled` (gate di generazione), l'identità del Cliente, `prescription_sales_enabled`, `support_email`, `client_terms_url`, `client_privacy_url`.
- Raccolta dati: [`../client-terms-template/intake-checklist/it.md`](../client-terms-template/intake-checklist/it.md).
- Regole, blocchi [CORE]/[CLIENT], formule vincolate, versionamento e stato: [`../client-terms-template/README.md`](../client-terms-template/README.md).

## Punti fermi (identici ai documenti canonici)

- Accettazione: «Inizia» accetta le Condizioni; il browser gestisce a parte il permesso per la fotocamera. Nessuna casella e nessun consenso per la misura (decisione del 21/12/2026, S-PDM-2.9). Spaarkly è titolare del trattamento. Il Cliente non accede ai dati AR PD Meter: riceve solo dati aggregati e anonimizzati.
- Flusso dati: la misura è calcolata sul dispositivo; immagini e punti del volto restano sul dispositivo. Spaarkly conteggia ogni misura per la licenza del Cliente e, insieme al conteggio, riceve il risultato e i dati tecnici della sessione (legittimo interesse). Il giudizio dell'Utente è facoltativo. La clausola breve non nomina il risultato, come gli estratti «in breve».
- Disclaimers: non dispositivo medico; stima digitale preliminare; non sostituisce la misurazione di un professionista qualificato della visione; età minima 18 anni.
- Regola prescrizioni: se `prescription_sales_enabled`, verifica professionale obbligatoria e stima mai presentata come misura definitiva.
