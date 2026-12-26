# EAN Lookup

Mobilanpassad webbapp/PWA för iPhone och Android. Skanna EAN-13/EAN-8 med kameran, slå upp SKU och produktnamn i `products.csv`.

## Publicera med GitHub Pages

1. Skapa ett nytt GitHub-repository, exempelvis `ean-lookup`.
2. Ladda upp alla filer och mappar i denna katalog till repositoryts rot.
3. Öppna **Settings → Pages**.
4. Under **Build and deployment**, välj **Deploy from a branch**.
5. Välj `main` och `/ (root)`, klicka **Save**.
6. Öppna den publicerade GitHub Pages-adressen på mobilen. Kameran fungerar på HTTPS.
7. På iPhone: Safari → Dela → Lägg till på hemskärmen. På Android: webbläsarens meny → Installera/Lägg till på startskärmen.

## Uppdatera produktregistret

Redigera `products.csv` i GitHub och gör commit. Appen hämtar inte ändringar automatiskt. Tryck på **Uppdatera CSV från GitHub** i appen när du vill läsa in den senaste filen.

CSV måste ha rubrikerna:

```csv
ean,sku,name
7312345678901,SKU-12345,Exempelprodukt ett
```

- `ean`: EAN-kod (EAN-13 eller EAN-8)
- `sku`: SKU-ID som ska visas
- `name`: produktnamn

UTF-8 rekommenderas. CSV-parsern stöder citattecken och kommatecken i fält.

## Viktigt

- Kameraåtkomst kräver HTTPS och att användaren godkänner kameran.
- Skanningsbiblioteket laddas från unpkg.com, så första laddningen av skanningsfunktionen kräver internet.
- Senast inlästa CSV sparas i webbläsarens lokala lagring. Manuell sökning fungerar därför även tillfälligt offline efter att registret har laddats.
- Exempelraderna i `products.csv` ska ersättas med ert riktiga produktregister.
