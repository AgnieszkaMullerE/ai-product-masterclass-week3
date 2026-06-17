# Architektura systemu — Mój Dzienniczek (moodiary)

> Wygenerowano: 2026-06-17 na podstawie analizy plików w `week-1/`.

---

## Przegląd systemu

Mój Dzienniczek to aplikacja webowa do prowadzenia dziennika nastroju. Użytkownik wpisuje codzienne notatki tekstem lub głosem, a system automatycznie wykrywa nastrój (5 poziomów: terrible → great) za pomocą AI. Kluczową funkcją jest wbudowany chatbot „Dr. Freud" — oparty na modelu językowym xAI Grok — który analizuje historię wpisów i prowadzi psychoanalityczną rozmowę z użytkownikiem. Aplikacja oferuje także REST API i serwer MCP (Model Context Protocol), co pozwala na integrację z zewnętrznymi klientami AI (np. Claude Desktop) oraz ze Skrótami Siri. Wyszukiwanie po historii wpisów działa hybrydowo: łączy indeks pełnotekstowy (FTS) z wyszukiwaniem semantycznym opartym na wektorach pgvector.

---

## Diagram architektury

```mermaid
flowchart TD
    subgraph Klient
        Browser["Przeglądarka\n(Next.js React)"]
        Siri["Skróty Siri\n(GET z ?k=)"]
        MCPClient["Klient MCP\n(Claude Desktop / inne)"]
    end

    subgraph Next.js_App["Next.js 16 (Vercel / lokalnie)"]
        UI["UI Components\nWeekBar, DayView, InputBar\nFreudChat, MoodPicker"]
        AuthMW["Middleware auth\n(Supabase SSR)"]

        subgraph API_Routes["API Routes (app/api/)"]
            EntriesRoute["POST /api/entries\nDodaj wpis + wnioskowanie nastroju"]
            EntriesAdd["GET /api/entries/add\nDodaj wpis (Siri / GET)"]
            EntriesSearch["GET /api/entries/search\nHybrid search"]
            FreudChat["POST /api/freud/chat\nChat z Freudem (sesja)"]
            FreudAsk["POST /api/freud/ask\nJednorazowe pytanie"]
            FreudSTT["POST /api/freud/transcribe\nSTT (Whisper)"]
            MCPRoute["GET|POST /api/mcp\nSerwer MCP (JSON-RPC 2.0)"]
            TokensRoute["GET|POST|DELETE /api/tokens\nZarządzanie tokenami API"]
        end

        LibSearch["lib/search.ts\nhybridSearch()"]
        LibStorage["lib/storage.ts\nCRUD wpisów"]
        LibFreudStore["lib/freud-storage.ts\nSesje Freuda"]
        LibPhotoStore["lib/photo-storage.ts\nZdjęcia"]
        LibRateLimit["lib/rate-limit.ts\nIn-memory rate limiter"]
        LibApiAuth["lib/api-auth.ts\nSprawdzanie tokenów API"]
    end

    subgraph Supabase
        AuthDB["Auth\n(email + hasło)"]
        EntriesTable["Tabela: entries\n(id, date, user_id, content HTML,\nmood, embedding vector)"]
        FreudTable["Tabela: freud_sessions\n(id, entry_id, date, messages JSON)"]
        PhotosTable["Tabela: entry_photos\n(id, user_id, date, storage_path)"]
        TokensTable["Tabela: api_tokens\n(id, user_id, token dzn_*, last_used_at)"]
        Storage["Storage bucket:\nentry-photos"]
        HybridFn["RPC: hybrid_search_entries()\n(FTS + pgvector, RRF ranking)"]
    end

    subgraph xAI_API["xAI API (api.x.ai)"]
        GrokChat["grok-4.3\n(chat Freuda)"]
        GrokMini["grok-3-mini\n(wnioskowanie nastroju)"]
        Whisper["whisper-large-v3\n(transkrypcja audio)"]
    end

    subgraph OpenAI_API["OpenAI API"]
        Embeddings["text-embedding-3-small\n(embeddingi wpisów)"]
    end

    subgraph Narzedzia_offline["Narzędzia offline (Node.js scripts)"]
        GenEmbeddings["generate_embeddings.js\nGenerowanie embeddingów\ndla istniejących wpisów"]
        UploadEntries["upload_entries.js\nMasowy import wpisów\n(dane seed)"]
        SeedData["diary_seed_data.json\nDane testowe"]
    end

    subgraph Figma_Plugin["Figma Plugin (figma-plugin-slider/)"]
        FigmaCode["code.js + manifest.json\n(plugin prototypowy)"]
    end

    Browser -->|"HTTPS"| AuthMW
    AuthMW --> UI
    UI --> LibStorage
    UI --> LibFreudStore
    UI --> LibPhotoStore
    UI -->|"fetch"| FreudChat
    UI -->|"fetch"| EntriesSearch
    UI -->|"fetch"| FreudSTT

    Siri -->|"GET ?k=ENTRIES_API_KEY"| EntriesAdd
    MCPClient -->|"JSON-RPC + X-API-Key / dzn_*"| MCPRoute

    EntriesRoute --> LibApiAuth
    EntriesRoute --> LibRateLimit
    EntriesRoute --> GrokMini
    FreudChat --> LibRateLimit
    FreudChat --> LibSearch
    FreudChat --> GrokChat
    FreudAsk --> LibApiAuth
    FreudAsk --> LibRateLimit
    FreudAsk --> GrokChat
    FreudSTT --> LibRateLimit
    FreudSTT --> Whisper
    MCPRoute --> LibApiAuth
    MCPRoute --> GrokMini
    MCPRoute --> GrokChat
    TokensRoute --> AuthDB

    LibSearch -->|"embed query"| Embeddings
    LibSearch -->|"RPC"| HybridFn
    LibStorage --> EntriesTable
    LibFreudStore --> FreudTable
    LibPhotoStore --> PhotosTable
    LibPhotoStore --> Storage
    LibApiAuth --> TokensTable

    GenEmbeddings -->|"batch upsert"| EntriesTable
    GenEmbeddings --> Embeddings
    UploadEntries --> SeedData
    UploadEntries --> EntriesTable
```

---

## Komponenty

| Nazwa | Odpowiedzialność | Technologia |
|---|---|---|
| **Next.js App** (`moj-dzienniczek/`) | Główna aplikacja webowa: UI, routing, API routes, middleware auth | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| **UI Components** (`components/`) | WeekBar (calendar), DayView (edytor), InputBar (chat trigger), FreudChat (bottom sheet), MoodPicker, TipTapEditor | React, TipTap (rich text), shadcn/ui, lucide-react |
| **API Routes** (`app/api/`) | REST endpoints dla wpisów, chatu Freuda, transkrypcji STT, serwer MCP, zarządzanie tokenami | Next.js Route Handlers |
| **lib/search.ts** | Hybrid search: generuje embedding zapytania → RPC do Supabase → RRF ranking | OpenAI API (`text-embedding-3-small`) + Supabase RPC |
| **lib/storage.ts** | CRUD wpisów dziennika (klient-side, anon key) | Supabase JS v2 |
| **lib/freud-storage.ts** | Persystencja sesji czatu z Freudem (upsert po `id`) | Supabase JS v2 |
| **lib/photo-storage.ts** | Upload/delete zdjęć (max 10 MB, 20 zdjęć/dzień), signed URLs | Supabase Storage |
| **lib/api-auth.ts** | Weryfikacja tokenów API: statyczny `ENTRIES_API_KEY` lub token `dzn_*` z tabeli `api_tokens` | Supabase admin client |
| **lib/rate-limit.ts** | In-memory rate limiter (token bucket, per-user lub per-IP) | Natywny JS `Map` |
| **generate_embeddings.js** | Skrypt offline: wypełnia kolumnę `embedding` dla wpisów bez embeddingu, partiami po 50 | Node.js, OpenAI API, Supabase admin |
| **upload_entries.js** | Skrypt offline: import wpisów z pliku JSON (`diary_seed_data.json`) do Supabase | Node.js, Supabase admin |
| **Figma Plugin** (`figma-plugin-slider/`) | Prototypowy plugin do Figmy | JavaScript, manifest Figma Plugin API |
| **Narzędzia week-1** (katalog główny) | Skrypty pomocnicze: generowanie PRD, seedowanie danych | Node.js, `docx` |

---

## Źródła danych

### Supabase (PostgreSQL + pgvector)

| Tabela / zasób | Co przechowuje | Jak odpytywana |
|---|---|---|
| `entries` | Wpisy dziennika: `id`, `user_id`, `date` (YYYY-MM-DD), `title`, `content` (HTML), `mood` (enum: terrible/bad/neutral/good/great), `embedding` (vector, pgvector), `created_at`, `updated_at` | CRUD przez Supabase JS; wyszukiwanie przez RPC `hybrid_search_entries` |
| `freud_sessions` | Historia czatu z Freudem: `id`, `entry_id`, `date`, `user_id`, `messages` (JSON array), timestampy | Upsert po `id`; odczyt po `entry_id` lub `date` |
| `entry_photos` | Metadane zdjęć: `id`, `user_id`, `date`, `storage_path`, `position`, `created_at` | Select po `date`; delete po `id` |
| `api_tokens` | Tokeny API: `id`, `user_id`, `name`, `token` (format `dzn_*`), `last_used_at`, `created_at` | Select/insert/delete przez admin client |
| **Storage bucket** `entry-photos` | Binarne pliki zdjęć (ścieżka: `{user_id}/{date}/{uuid}.{ext}`) | Upload/delete przez Supabase Storage; dostęp przez signed URL (TTL 3600 s) |
| **RPC** `hybrid_search_entries` | Funkcja PostgreSQL łącząca FTS (`ts_vector`) i wyszukiwanie wektorowe (pgvector cosine), ranking RRF | Wywołanie przez `admin.rpc(...)` z parametrami: `query_text`, `query_embedding`, `match_count`, `p_user_id`, wagi |

### Supabase Auth

Zarządzanie sesjami użytkownika (email + hasło). Middleware (`lib/supabase/middleware.ts`) odświeża sesję przy każdym żądaniu.

---

## Integracje i połączenia

| Integracja | Kierunek | Uwierzytelnienie | Do czego służy |
|---|---|---|---|
| **xAI API** (`api.x.ai`) | out | Bearer token (`XAI_API_KEY`) | Chat Freuda (`grok-4.3`), wnioskowanie nastroju (`grok-3-mini`), transkrypcja audio (`whisper-large-v3`) |
| **OpenAI API** (`api.openai.com`) | out | Bearer token (`OPENAI_API_KEY`) | Generowanie embeddingów zapytań (`text-embedding-3-small`) podczas wyszukiwania + skrypt backfill |
| **Supabase** (cloud) | out | Anon key (`NEXT_PUBLIC_SUPABASE_ANON_KEY`) — klient, Service Role Key (`SUPABASE_SERVICE_ROLE_KEY`) — serwer/admin | Wszystkie operacje DB, auth, storage |
| **MCP Server** (`/api/mcp`) | in (JSON-RPC) | `X-API-Key` lub `Authorization: Bearer` → token statyczny lub `dzn_*` z DB | Zewnętrzne klienty AI (np. Claude Desktop) mogą dodawać wpisy, pobierać wpisy, pytać Freuda |
| **REST API** (`/api/entries`, `/api/freud/ask`) | in | `X-API-Key` / `Authorization: Bearer` (j.w.) | Zewnętrzne aplikacje, automatyzacje |
| **Skróty Siri** (`GET /api/entries/add`) | in | `?k=ENTRIES_API_KEY` (URL param, dla wstecznej kompatybilności) lub nagłówek | Dodawanie wpisów głosowo przez Siri |
| **Vercel** | hosting | — | Deployment Next.js (plik `vercel.json` obecny, pusty — konfiguracja domyślna) |

**Nagłówki bezpieczeństwa** skonfigurowane w `next.config.ts`: CSP, X-Frame-Options DENY, nosniff, XSS Protection, Permissions-Policy (mikrofon dozwolony dla STT).

---

## Przepływ danych

### 1. Nowy wpis (ścieżka webowa)
```
Użytkownik (przeglądarka)
  → wpisuje tekst w TipTapEditor / nagrywa głos
  → [opcja głosowa] POST /api/freud/transcribe → xAI Whisper → tekst
  → saveEntry() (lib/storage.ts) → Supabase entries (upsert)
  → [opcjonalnie] zmiana nastroju → saveEntry() z nowym mood
```

### 2. Nowy wpis (API zewnętrzne / Siri)
```
Klient zewnętrzny / Siri
  → POST /api/entries  LUB  GET /api/entries/add?c=...&d=...&m=...
  → checkApiAuth() — weryfikacja tokenu
  → [jeśli brak mood] inferMoodWithAI() → xAI grok-3-mini → mood
  → [fallback] inferMoodLocally() — regex na treści
  → Supabase entries (insert / append)
```

### 3. Wnioskowanie nastroju (szczegóły)
```
treść wpisu
  → fetch xAI grok-3-mini (max_tokens: 10, zwraca jedno słowo)
  → [błąd API] → inferMoodLocally() (regex PL)
  → mood: terrible | bad | neutral | good | great
```

### 4. Chat z Freudem
```
Użytkownik → FreudChat component
  → POST /api/freud/chat
  → checkRateLimit (30 req/h per user)
  → hybridSearch(userId, lastMessage) → lib/search.ts
      → OpenAI embedQuery() → text-embedding-3-small → vector
      → Supabase RPC hybrid_search_entries() → top-20 wpisów (RRF)
  → pobierz ostatnie 7 wpisów (deduplication)
  → zbuduj kontekst [relevant entries + recent entries]
  → fetch xAI grok-4.3 (system prompt Freuda + kontekst + historia)
  → odpowiedź → UI → saveFreudSession() → Supabase freud_sessions
```

### 5. MCP (Claude Desktop / zewnętrzny klient AI)
```
Klient MCP
  → POST /api/mcp  (JSON-RPC 2.0)
  → checkApiAuth()
  → tools/list  → zwraca: add_entry, ask_freud, get_entry
  → tools/call "add_entry" → inferMoodWithAI + Supabase insert
  → tools/call "ask_freud" → Supabase select + xAI grok-4.3
  → tools/call "get_entry" → Supabase select
```

### 6. Wyszukiwanie semantyczne
```
GET /api/entries/search?q=...
  → Supabase auth (sesja użytkownika)
  → hybridSearch():
      → OpenAI text-embedding-3-small → wektor 1536D
      → Supabase RPC hybrid_search_entries (FTS + pgvector cosine, RRF)
  → zwraca wyniki z ftsRank, semanticRank, rrfScore
```

### 7. Backfill embeddingów (offline)
```
node generate_embeddings.js
  → Supabase admin: SELECT entries WHERE embedding IS NULL
  → partiami po 50: OpenAI text-embedding-3-small
  → Supabase admin: UPDATE entries SET embedding = [...]
```

---

## Hosting i deployment

| Element | Gdzie / jak |
|---|---|
| **Aplikacja Next.js** | Vercel (plik `vercel.json` obecny, konfiguracja pusta → domyślne ustawienia Vercel). Lokalnie: `npm run dev` (port 3000) |
| **Baza danych i auth** | Supabase cloud (URL: `https://wtjilxnalhrmfyxiceae.supabase.co`, widoczny w skrypcie `generate_embeddings.js`) |
| **Storage (zdjęcia)** | Supabase Storage, bucket `entry-photos` |
| **Rate limiting** | In-memory (`Map` w procesie Next.js) — nie przeżywa restartu, nie działa multi-instance |
| **Zmienne środowiskowe** | `.env.local` (lokalnie); w Vercel przez panel projektu |

### Wymagane zmienne środowiskowe

| Zmienna | Rola |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | URL projektu Supabase (publiczny) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Klucz anon Supabase (publiczny, używany po stronie klienta) |
| `SUPABASE_SERVICE_ROLE_KEY` | Klucz service role (tylko serwer — pełen dostęp do DB) |
| `XAI_API_KEY` | Klucz API xAI (Grok chat + mood inference + Whisper STT) |
| `OPENAI_API_KEY` | Klucz OpenAI (embeddingi do wyszukiwania semantycznego) |
| `ENTRIES_API_KEY` | Statyczny klucz do REST API i serwera MCP (Siri, klienty zewnętrzne) |

---

## Otwarte pytania / TODO

- **Brak automatycznego generowania embeddingów po zapisie wpisu** — embeddingi dla nowych wpisów tworzone są tylko przez skrypt offline `generate_embeddings.js`. Wyszukiwanie semantyczne nie zadziała dla nowych wpisów dopóki skrypt nie zostanie uruchomiony ręcznie. [do weryfikacji: czy jest webhook/trigger w Supabase?]
- **Rate limiter in-memory** — `lib/rate-limit.ts` trzyma stan w `Map` w pamięci procesu. Na Vercel (serverless/multi-instance) limity nie działają globalnie — każda instancja ma własny licznik.
- **Jeden użytkownik na bazę** — kod w `api/entries/route.ts` i `api/mcp/route.ts` przy tworzeniu nowego wpisu przez API pobiera `user_id` z pierwszego istniejącego rekordu lub z pierwszego konta auth. Architektura zakłada jednego użytkownika na projekt Supabase.
- **Figma Plugin** (`figma-plugin-slider/`) — tylko pliki `code.js` i `manifest.json`, brak dokumentacji co plugin robi. [do weryfikacji]
- **Klucz `ENTRIES_API_KEY` w URL** (`?k=`) dla Siri — komentarz w kodzie opisuje to jako "wsteczną kompatybilność". Transmisja klucza w URL oznacza jego obecność w logach serwera.
- **`OPENAI_API_KEY` wymagany** — funkcja `embedQuery()` zwraca `null` gdy klucz nie jest ustawiony, co sprawia że `hybridSearch()` zwraca pustą tablicę. Chat Freuda działa bez embeddingów (fallback na ostatnie 7 wpisów), ale wyszukiwanie `/api/entries/search` zwróci pusty wynik.
- **Deployment Vercel** — `vercel.json` jest pusty. Nie ustalono, czy aplikacja jest aktywnie wdrożona na Vercel, czy działa wyłącznie lokalnie.
