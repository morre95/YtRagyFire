# Kanalsök

En lokal webbapp för att ställa frågor om YouTube-kanaler. Välj en importerad kanal och få fram undertextutdrag med länkar till rätt tidpunkt. Med en OpenAI API-nyckel får du också semantisk sökning och ett svar med numrerade källhänvisningar.

## Starta

Packa upp projektet och öppna en terminal i mappen `kanalsok`. Du behöver Python 3.10 eller senare med SQLite FTS5, som ingår i vanliga Python-installationer.

```sh
python3 app.py
```

Öppna [Kanalsök](http://127.0.0.1:8765) i webbläsaren. Klicka på **Prova demo** och sedan **Sök i kanalen** för att testa med två fiktiva videor. På Windows kan du använda `py -3` i stället för `python3`.

## Importera en YouTube-kanal

Installera yt-dlp med samma Python som du använder för appen.

```sh
python3 -m pip install -U "yt-dlp[default]"
```

Om din Python-installation kräver en virtuell miljö, kör `python3 -m venv .venv`, sedan `source .venv/bin/activate` (på Windows `.venv\Scripts\Activate.ps1`) innan du installerar och startar appen. Se [yt-dlp:s installationsanvisningar](https://github.com/yt-dlp/yt-dlp#dependencies) om den ber om en JavaScript-motor.

1. Ange en kanallänk eller ett `@kanalnamn`.
2. Välj hur många av de senaste videorna från kanalens flik **Videor** du vill gå igenom. Börja gärna med en till tre.
3. Ange språkkoder i prioriteringsordning, till exempel `sv,en` eller `en-US,en`.
4. Välj den importerade kanalen och ställ din fråga.

Importen väljer ett spår per video enligt din språkordning. Den använder manuella undertexter och automatiska undertexter på originalspråket. Videor utan ett sådant spår på de angivna språken hoppas över. En ny import hoppar över videor som redan finns.

Vid HTTP 429 avbryts importen. Det som redan har importerats finns kvar. Vänta innan du försöker igen och börja gärna med en video. Om du anger ett enda språk kan yt-dlp välja och hämta spåret i samma körning. För en engelskspråkig kanal kan du ange `en`.

Om en enskild video misslyckas kan du öppna **Importfel per video** för att se vilket steg som gick fel och vilket felmeddelande yt-dlp gav.

Du kan också lägga in en egen SRT- eller VTT-fil via **Lägg till en undertextfil**. Ange kanalens `UC…`-ID för att lägga en manuell import i samma index som en befintlig automatisk import.

## Aktivera AI-svar

Sätt miljövariabeln `OPENAI_API_KEY` i terminalen och starta om appen därifrån. Exemplet nedan för bash läser in nyckeln utan att visa den.

```sh
read -rsp 'OpenAI API-nyckel: ' OPENAI_API_KEY
export OPENAI_API_KEY
python3 app.py
```

I PowerShell 7 kan du använda `$env:OPENAI_API_KEY = Read-Host "OpenAI API-nyckel" -MaskInput` före start. Appen använder `text-embedding-3-small` och, som standard, `gpt-6.1-terra` för svaren. Du kan ändra svarsmodellen via `OPENAI_MODEL`. API-anrop debiteras av OpenAI. När du frågar om en riktig kanal skickas din fråga och relevanta utdrag till OpenAI. Vid första AI-frågan om en kanal skickas även kanalens indexerade utdrag för att skapa sökvektorer. Utan nyckel körs textsökningen lokalt.

## Så fungerar sökningen

Undertexterna delas in i korta avsnitt med starttid och sparas i `kanalsok.sqlite3`. SQLite FTS5 rangordnar träffar på ord. Med AI aktiverat kombineras den rangordningen med semantisk sökning bland kanalens vektorer. Upp till sex utdrag används som underlag för svaret. Vektorerna sparas lokalt för efterföljande frågor. Sökningen täcker de videor och undertexter som faktiskt importerats, och tidslänken leder till början av respektive utdrag.
