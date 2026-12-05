# Kanalsök

En lokal webbapp för att ställa frågor om YouTube-kanaler. Välj en importerad kanal och få fram undertextutdrag med länkar till rätt tidpunkt. Med en OpenAI API-nyckel får du också semantisk sökning och ett svar med numrerade källhänvisningar.

## Starta

Installera [uv](https://docs.astral.sh/uv/getting-started/installation/) och kör följande i projektmappen. uv hanterar Python 3.11 eller senare och installerar appens Python-beroenden automatiskt. Python behöver stöd för SQLite FTS5, som ingår i vanliga installationer.

```sh
uv run app.py
```

Öppna adressen som visas i terminalen. Appen använder port 8765 om den är ledig och väljer annars en ledig port. Du kan ange en port själv med `uv run app.py --port 8766`. Klicka på **Prova demo** och sedan **Sök i kanalen** för att testa med två fiktiva videor.

## Importera en YouTube-kanal

yt-dlp installeras automatiskt när du startar appen med `uv run app.py`. För att uppdatera yt-dlp, kör `uv lock --upgrade-package yt-dlp` och starta om appen. Om yt-dlp ber om en JavaScript-motor, se [yt-dlp:s guide för JavaScript](https://github.com/yt-dlp/yt-dlp/wiki/EJS).

1. Ange en kanallänk eller ett `@kanalnamn`.
2. Välj hur många av de senaste videorna från kanalens flik **Videor** du vill gå igenom. Börja gärna med en till tre.
3. Ange språkkoder i prioriteringsordning, till exempel `sv,en` eller `en-US,en`.
4. Välj den importerade kanalen och ställ din fråga.

Importen väljer ett spår per video enligt din språkordning. Den använder manuella undertexter och automatiska undertexter på originalspråket. Videor utan ett sådant spår på de angivna språken hoppas över. En ny import hoppar över videor som redan finns.

Vid HTTP 429 pausar appen importen. Det som redan har importerats finns kvar. Vänta innan du försöker igen och börja gärna med en video. För en engelskspråkig kanal kan du ange `en`.

Om en enskild video misslyckas kan du öppna **Importfel per video** för att se vilket steg som gick fel och vilket felmeddelande yt-dlp gav.

Du kan också lägga in en egen SRT- eller VTT-fil via **Lägg till en undertextfil**. Ange kanalens `UC…`-ID för att lägga en manuell import i samma index som en befintlig automatisk import.

## Aktivera AI-svar

Sätt miljövariabeln `OPENAI_API_KEY` i terminalen och starta om appen därifrån. Exemplet nedan för bash läser in nyckeln utan att visa den.

```sh
read -rsp 'OpenAI API-nyckel: ' OPENAI_API_KEY
export OPENAI_API_KEY
uv run app.py
```

I PowerShell 7 kan du använda `$env:OPENAI_API_KEY = Read-Host "OpenAI API-nyckel" -MaskInput` före start. Appen använder `text-embedding-3-small` och, som standard, `gpt-6.1-terra` för svaren. Du kan ändra svarsmodellen via `OPENAI_MODEL`. API-anrop debiteras av OpenAI. När du frågar om en riktig kanal skickas din fråga och relevanta utdrag till OpenAI. Vid första AI-frågan om en kanal skickas även kanalens indexerade utdrag för att skapa sökvektorer. Utan nyckel körs textsökningen lokalt.

## Så fungerar sökningen

Undertexterna delas in i korta avsnitt med starttid och sparas i `kanalsok.sqlite3`. SQLite FTS5 rangordnar träffar på ord. Med AI aktiverat kombineras den rangordningen med semantisk sökning bland kanalens vektorer. Upp till sex utdrag används som underlag för svaret. Vektorerna sparas lokalt för efterföljande frågor. Sökningen täcker de videor och undertexter som faktiskt importerats, och tidslänken leder till början av respektive utdrag.
