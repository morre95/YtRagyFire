# Kanalsök

En lokal webbapp för att ställa frågor om YouTube-kanaler. Sök i en eller flera importerade kanaler och få fram undertextutdrag med länkar till rätt tidpunkt. Qwen hittar relevanta utdrag lokalt. Med en OpenAI API-nyckel kan appen också skriva ett svar med numrerade källhänvisningar.

## Starta

Installera [uv](https://docs.astral.sh/uv/getting-started/installation/) och kör följande i projektmappen. uv hanterar Python 3.11 eller senare och installerar appens Python-beroenden automatiskt. Python behöver stöd för SQLite FTS5, som ingår i vanliga installationer.

```sh
uv run app.py
```

Öppna adressen som visas i terminalen. Appen använder port 8765 om den är ledig och väljer annars en ledig port. Du kan ange en port själv med `uv run app.py --port 8766`.

På Linux x86-64 installerar uv CUDA-paketen för lokal sökning. Vid första sökningen hämtar appen Qwen3-VL-Embedding-2B från Hugging Face, cirka 4,3 GB. Appen kör modellen på NVIDIA-grafikkortet och skapar sökvektorer för den valda kanalens undertexter. Det kan ta en stund första gången. [Qwens modellkort](https://huggingface.co/Qwen/Qwen3-VL-Embedding-2B)

Om CUDA saknas använder appen ordsökning med SQLite FTS5. Du kan också välja enbart ordsökning med `uv run --no-group cuda app.py --keyword-only`.

## Importera en YouTube-kanal

yt-dlp installeras automatiskt när du startar appen med `uv run app.py`. För att uppdatera yt-dlp, kör `uv lock --upgrade-package yt-dlp` och starta om appen. Om yt-dlp ber om en JavaScript-motor, se [yt-dlp:s guide för JavaScript](https://github.com/yt-dlp/yt-dlp/wiki/EJS).

1. Ange en kanallänk eller ett `@kanalnamn`. När du skriver `@` följt av minst två tecken visar appen kanalförslag från YouTube.
2. Välj **Senaste videor**, **Alla videor** eller **Datumintervall**. De två senare söker i kanalens offentliga uppladdningar, inklusive Shorts och arkiverade livesändningar. Med **Alla videor** visas hur många videor som finns på kanalen, hur många av dem som redan är importerade och hur många som återstår. Siffrorna visas när du har valt ett kanalförslag eller lämnat länkfältet och videolistan har hämtats. Låt sidan vara öppen medan importen pågår.
3. Ange språkkoder i prioriteringsordning, till exempel `sv,en` eller `en-US,en`.
4. Ange valfria kategorier och taggar innan du importerar. Skriv flera namn med kommatecken mellan dem. Fälten föreslår namn som redan används, och du kan skriva egna. Du kan också ange kategorier och taggar när du lägger till en undertextfil.
5. Välj den importerade kanalen och ställ din fråga. Kanalväljaren grupperar kanalerna efter kategori. Fältet **Sök bland importerade kanaler** ger förslag från den lokala databasen när du skriver ett kanalnamn eller en kategori.

Under kanalväljaren visar appen hur många offentliga uppladdningar som är nyare än den senast publicerade videon du har importerat från kanalen. **Importera nyare videor** hämtar dem från äldst till nyast och använder undertextspråken från importformuläret. Med **Kontrollera igen** kan du uppdatera antalet.

Importen väljer ett spår per video enligt din språkordning. Den använder manuella undertexter och automatiska undertexter på originalspråket. Videor utan ett sådant spår på de angivna språken hoppas över. En ny import hoppar över videor som redan finns.

För **Datumintervall** anger du **Från och med** och **Till och med**. Båda dagarna ingår, och videons publiceringsdatum räknas i UTC. Datumkontrollen startar när du klickar på **Importera kanal**. Appen sparar kända datum och hämtar undertexter för de videor i intervallet som återstår att importera. Första importen kan ta tid på stora kanaler.

Vid HTTP 429 pausar appen importen. Det som redan har importerats finns kvar. Vänta innan du försöker igen och börja gärna med en video. För en engelskspråkig kanal kan du ange `en`.

Om en enskild video misslyckas kan du öppna **Importfel per video** för att se vilket steg som gick fel och vilket felmeddelande yt-dlp gav.

Du kan också lägga in en egen SRT- eller VTT-fil via **Lägg till en undertextfil**. Ange kanalens `UC…`-ID för att lägga en manuell import i samma index som en befintlig automatisk import.

## Kanalsidor

Välj en importerad kanal och klicka på **Öppna kanalsidan**. Vid första besöket använder appen ett urval av undertextutdrag från varje importerad video för att skapa en kort sammanfattning med den konfigurerade svarsmodellen. Utdragen skickas till OpenAI vid genereringen. Sammanfattningen sparas i den lokala databasen och visas även när du öppnar sidan senare.

Använd **Redigera** för att ändra texten eller **Generera ny sammanfattning** för att ersätta den med en sammanfattning av de videor som finns importerade då. Du kan också skriva en sammanfattning själv.

Under **Kategorier och taggar** kan du redigera kanalens kategorier och ge kanalen en eller flera taggar. Taggfältet föreslår `tutorial`, `nyheter`, `intervju`, `föreläsning` och taggar du redan använder. Du kan också skriva egna taggar. Skriv flera namn med kommatecken mellan dem. Kanalväljaren grupperar kanalerna efter kategori och visar kanaler utan kategori under **Utan kategori**.

## Fråga flera kanaler

Öppna **Avancerad sökning** under **Ställ en fråga**, markera minst två kanaler och skriv din fråga. Du kan kombinera filtret för kanalnamn eller kategori med menyn **Tagg**. Markerade kanaler visas under listan medan du byter filter. Appen visar upp till tre undertextutdrag per kanal med kanalnamn och tidslänk. Med AI-svar aktiverat får du ett gemensamt svar som anger vilka kanaler uppgifterna kommer från.

## Aktivera AI-svar

Om `OPENAI_API_KEY` redan finns i terminalens miljö räcker det att starta appen med `uv run app.py`. Annars kan du läsa in nyckeln utan att visa den med följande kommandon i bash.

```sh
read -rsp 'OpenAI API-nyckel: ' OPENAI_API_KEY
export OPENAI_API_KEY
uv run app.py
```

I PowerShell 7 kan du använda `$env:OPENAI_API_KEY = Read-Host "OpenAI API-nyckel" -MaskInput` före start. Standardmodellen för svar är `gpt-6.1-terra`. Du kan ändra den via `OPENAI_MODEL`. När du ställer en fråga skickar appen frågan och de valda undertextutdragen till OpenAI för att skriva svaret. Enkel sökning skickar upp till sex utdrag. Avancerad sökning skickar upp till tre per vald kanal. API-anrop debiteras av OpenAI.

## Så fungerar sökningen

Undertexterna delas in i korta avsnitt med starttid och sparas i den lokala, Git-ignorerade filen `kanalsok.sqlite3`. SQLite FTS5 rangordnar träffar på ord. Qwen kombinerar ordträffarna med träffar utifrån textens betydelse. Vektorerna sparas per modell och återanvänds vid nästa fråga. Befintliga undertexter indexeras med Qwen första gången du söker i kanalen. Tidslänken leder till början av respektive utdrag.
