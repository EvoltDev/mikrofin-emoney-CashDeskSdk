# Mikrofin EMoney CashDesk SDK – Detaljna dokumentacija

## Šta je Mikrofin EMoney CashDesk SDK?

Mikrofin.EMoney.CashDeskSdk je .NET biblioteka koja omogućava vašoj aplikaciji
da se poveže na Mikrofin EMoney Core API putem WebSocket konekcije i obavlja rad
sa blagajnom (Cash Desk).

Pomoću ovog SDK-a možete:
- slati poruke uz pomoc vec definisanih metoda prema Mikrofin EMoney Core API-u:
  - LoginAsync
  - CreatePaymentAsync
  - CancelPaymentAsync
  - StornoPaymentAsync
  - CreateCashInAsync
  - CancelCashInAsync
  - CreateCashOutAsync
  - CompleteCashOutAsync
  - CancelCashOutAsync

- primati jasno definisane događaje koje integracija može
  pretvoriti u UI obavijesti ili poslovnu logiku:
  - CashierLoginSucceeded
  - CashierLoginFailed
  - PaymentCreated
  - TransactionCreateFailed
  - PaymentCompleted
  - PaymentStornoResultReceived
  - CashInCreated
  - CashInCompleted
  - CashOutCreated
  - CashOutPaidByUser
  - CashOutCompleted
  - GeneralErrorReceived

SDK sakriva kompletnu WebSocket komunikaciju, tako da vi radite samo sa jasnim C# metodama i događajima.

Pregled odgovora: [Događaji](#događaji) · [Katalog grešaka](#katalog-grešaka)

## Kako SDK radi?
1.	SDK uspostavlja jednu stalnu WebSocket vezu prema EMoney API-ju
2.	Vi šaljete zahtjeve metodama kao što su:
   - LoginAsync
   - CreatePaymentAsync
   - CancelPaymentAsync
   - StornoPaymentAsync
   - CreateCashInAsync
   - CancelCashInAsync
   - CreateCashOutAsync
   - CompleteCashOutAsync
   - CancelCashOutAsync
3.	Server vam vraća odgovore kroz događaje (events), npr.:
   - PaymentCreated
   - PaymentCompleted
   - PaymentStornoResultReceived
   - TransactionCreateFailed
   - CashInCreated
   - CashInCompleted
   - CashOutCreated
   - CashOutPaidByUser
   - CashOutCompleted
4.	Te događaje možete koristiti za:
   - prikaz QR koda,
   - obavijesti korisniku,
   - pokretanje poslovne logike u aplikaciji.


## Tehnički zahtjevi

Prije nego počnete, potrebno je sljedeće:

Softverski zahtjevi
  - .NET 6.0 ili noviji
  - Ili bilo koje runtime okruženje koje podržava .NET Standard 2.0

Sistemski zahtjevi
  - Kreiran blagajnički (cashier) račun u EMoney Core sistemu
  - Pristup WebSocket endpointu:
    - Lokalno:

      `ws://localhost:5000/ws/cashdesk`
    - Dev / Test

      `wss://test-api-emoney.mfsoftware.com/ws/cashdesk`
    - Prod

      `wss://api.totopay.ba/ws/cashdesk`

## Instalacija SDK-a
Opcija 1: preko .NET CLI (NuGet paket)

```bash
dotnet add package Mikrofin.EMoney.CashDeskSdk
```

Opcija 2: ručno u .csproj fajlu

```xml
<ItemGroup>
    <PackageReference Include="Mikrofin.EMoney.CashDeskSdk" Version="x.y.z" />
</ItemGroup>
```

## Kreiranje i konfiguracija klijenta
Prvi korak u kodu je konfiguracija CashDeskClient-a.
```csharp
var options = new CashDeskClientOptions(
    new Uri("wss://<your-host>/ws/cashdesk"))
{
    KeepAliveInterval = TimeSpan.FromSeconds(30),
    ReceiveBufferSize = 32 * 1024,
    DiagnosticLogger = message =>
        logger.LogInformation("[CashDeskSdk] {Message}", message)
};

await using var client = new CashDeskClient(options);
```
### Obavezni parametri
- `Endpoint` – puni `ws://` ili `wss://` Mikrofin EMoney Core API URL izloženog CashDesk endpointa.

### Dodatne postavke
- `KeepAliveInterval` – period slanja pingova (default 30 sek).
- `ReceiveBufferSize` – veličina buffera za prijem frame-ova (default 32 KB).
- `Headers` – kolekcija custom zaglavlja (trenutno nije neophodna; koristite samo ako vam gateway naknadno zatraži dodatne header-e).
- `DiagnosticLogger` – callback za logovanje lifecycle događaja (spajanje, diskonekcija).


## Tipičan tok integracije

1. Instancirati `CashDeskClient` (prethodno poglavlje)
2. pretplatiti se na događaje
```csharp
client.CashierLoginSucceeded += (_, payload) =>
{
    Console.WriteLine($"Cashier {payload.Cashier.UserName} logged in.");
};

client.PaymentCompleted += (_, payload) =>
{
    Console.WriteLine($"Payment {payload.Payment.Id} completed.");
};
client.CashInCompleted += (_, payload) =>
{
    Console.WriteLine($"CashIn {payload.CashIn.Id} completed.");
};
client.CashOutCompleted += (_, payload) =>
{
    Console.WriteLine($"CashOut {payload.CashOut.Id} completed.");
};
```
2. Uspostaviti WebSocket konekciju
```csharp
await client.ConnectAsync(ct);
```
3. Prijaviti blagajnika (Login)
```csharp
await client.LoginAsync(
    new CashierLoginRequest(accountId, username, password), ct);
```
4. Po potrebi pozivati:
   - `CreatePaymentAsync` sa linijama artikala, valutom i metapodacima.
   - `CancelPaymentAsync(paymentId)` za otkazivanje pending placanja.
   - `StornoPaymentAsync(paymentId)` za storno uspješnog plaćanja.
   - `CreateCashInAsync` sa iznosom, valutom.
   - `CancelCashInAsync(cashInId)` za otkazivanje cashIna.
   - `CreateCashOutAsync` sa iznosom, valutom.
   - `CompleteCashOutAsync(cashOutId)` za potvrdu placanja.
   - `CancelCashOutAsync(cashOutId)` za otkazivanje cashOuta.


```csharp
await client.CreatePaymentAsync(
    new CashDeskPaymentCreateRequest(
        totalAmount: 25.00m,
        currency: "BAM",
        lineItems: new[]
        {
            new CashDeskPaymentLineItemRequest("Brasno", 25.00m)
        },
        paymentMetadata: Array.Empty<CashDeskPaymentMetadata>()),
    cancellationToken);
```

```csharp
await client.CancelPaymentAsync(paymentId, cts.Token);
```

Za završeno plaćanje pošaljite storno zahtjev kroz istu prijavljenu WebSocket vezu:

```csharp
await client.StornoPaymentAsync(paymentId, cts.Token);
```

Na žici se šalje `{"type":"payment.storno","payload":{"paymentId":"<payment GUID>"}}`.
Odgovor `payment.storno.result` sadrži `storno` i osvježeni `payment`.
`storno.state` može stići kao broj: `Processing = 0`, `BankRejected = 1`,
`NeedsReconciliation = 2`, `WalletPending = 3`, `Completed = 4`.
Plaćanje označite storniranim samo kada je `Storno.IsCompleted` true.
`cashdesk.error` sadrži `code` i `message` kada server odbije zahtjev.

Akciju ponudite za uspješno plaćanje unutar 30 minuta od završetka, uz CoreApi
kao konačni autoritet za provjeru. Trenutni `PaymentDetailsResponse` sa servera
ne sadrži vrijeme završetka; sample za lokalni prikaz računa 30 minuta od prijema
`payment.completed` događaja. `CancelPaymentAsync` važi samo za pending plaćanja.
Ponovljeni storno zahtjev vraća pohranjeno stanje operacije; neriješena bankovna ili
wallet stanja zahtijevaju administratorsko usklađivanje ili ponovni pokušaj.

```csharp
await client.CreateCashInAsync(
    new CashDeskCashInCreateRequest(
        totalAmount: 25.00m,
        currency: "BAM",
        cancellationToken);
```

```csharp
await client.CancelCashInAsync(cashInId, cts.Token);
```

```csharp
await client.CreateCashOutAsync(
    new CashDeskCashOutCreateRequest(
        totalAmount: 25.00m,
        currency: "BAM",
        cancellationToken);
```

```csharp
await client.CancelCashOutAsync(cashOutId, cts.Token);
```

5. Rukovati događajima koje server šalje (npr. `PaymentCreated`, `PaymentCompleted`, `cashInCreated`, ...).
6. Na gašenje aplikacije ili gubitak konekcije pozvati `DisconnectAsync` i
   `DisposeAsync` (ili koristiti `await using` kao u primjerima).
```csharp
await client.DisconnectAsync();
```

## Događaji

| Događaj                 | Opis                                                      | Payload (ključna polja)                                                                                                                                             |
|-------------------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `CashierLoginSucceeded` | Server je prihvatio `cashier.login`.                      | `Cashier` (AccountId, UserName, Location…), opciona polja `PendingPayment` + `PaymentDeepLink`, `PendingCashIn` + `CashInDeepLink`, `PendingCashOut` + `CashOutDeepLink` (zavisno od tipa pending transakcije). |
| `CashierLoginFailed`    | Prijava odbijena.                                         | `CashDeskErrorPayload` – `Code` (npr. `InvalidCredentials`) i `Message`. Nijedno polje nije `null`; koristi ih za prikaz operateru ili za audit log.  |
| `PaymentCreated`        | `payment.create` uspješan.                                | `PaymentCreatedPayload` – `Payment` (`PaymentDetailsResponse`: Id, Amount, Currency, Status, Metadata, LineItems), obavezni `PaymentDeepLink`.                      |
| `TransactionCreateFailed` | Kreiranje transakcije odbijeno (`transaction.create.error`). | `TransactionCreateErrorPayload` – nasljeđuje `CashDeskErrorPayload`. Opciona polja: `PendingPayment` + `PaymentDeepLink`, `PendingCashIn` + `CashInDeepLink`, `PendingCashOut` + `CashOutDeepLink` (zavisno od tipa transakcije), uz `Code` i `Message`. |
| `PaymentCompleted`      | Korisnik je završio plaćanje (`payment.completed`).       | `PaymentCompletedPayload` – `Payment` (iste strukture kao iznad) i `UserId` koji je inicirao završetak.                                                             |
| `PaymentStornoResultReceived` | Rezultat `payment.storno`. | `PaymentStornoResultPayload` – `Storno` (`StornoReference`, `PaymentId`, `Amount`, `State`, `Error`, `BankSteps`) i osvježeni `Payment`. Uspjeh samo ako je `Storno.IsCompleted` true. |
| `GeneralErrorReceived`  | Šalje se `cashdesk.error` za sve ostale greške protokola. | `CashDeskErrorPayload` – `Code`, `Message`. Koristite za prikaz korisniku ili logovanje; može značiti da je server odbio komandu zbog stanja uređaja.               |
| `ConnectionClosed`      | Konekcija zatvorena sa bilo koje strane.                  | `ConnectionClosedEventArgs` – `Status` (npr. `NormalClosure`, `AbnormalClosure`), `Description` (poruka servera ili izuzetak). Korisno za prikaz i za retry logiku. |
| `CashInCreated`         | `cashIn.create` uspješan.                                 | `CashInCreatedPayload` – `CashIn` (`CashInDetailsResponse`: Id, Amount, Currency, Status, Location, CreatedAt), obavezni `CashInDeepLink`.                          |
| `CashInCompleted`       | Korisnik je završio cashIn (`cashIn.completed`).          | `CashInCompletedPayload` – `CashIn` (iste strukture kao iznad) i `UserId` koji je inicirao završetak.                                                               |
| `CashOutCreated`        | `cashOut.create` uspješan.                                | `CashOutCreatedPayload` – `CashOut` (`CashOutDetailsResponse`: Id, Amount, Currency, Status, Location, CreatedAt), obavezni `CashOutDeepLink`.                      |
| `CashOutPaidByUser`     | cashOut uplacen od strane usera                           | `CashOutPaidByUserPayload` – `CashOut` (`CashOutDetailsResponse`: Id, Amount, Currency, Status, Location, CreatedAt) i `UserId` koji je inicirao uplatu.            |
| `CashOutCompleted`      | Korisnik je završio cashOut (`cashOut.completed`).        | `CashInCompletedPayload` – `CashOut` (iste strukture kao iznad) i `UserId` koji je inicirao završetak.                                                              |

## Katalog grešaka

Server vraća `code` i `message` u payloadu greške. `code` koristite za programsko
razlikovanje slučajeva, a `message` za dodatni kontekst (može sadržavati detalje
banke i ne treba ga tretirati kao stalnu vrijednost). SDK ne definiše zatvoren
enum kodova: prosljeđuje tekst koji je poslao Core API. Greške stižu kroz
`CashierLoginFailed` (`cashier.login.error`), `TransactionCreateFailed`
(`transaction.create.error`) ili `GeneralErrorReceived` (`cashdesk.error`).

### Prijava (`CashierLoginFailed`)

| `code` | Značenje |
|---|---|
| `InvalidLoginPayload` | Payload za prijavu nije moguće deserializirati ili je `null`. |
| `InvalidCredentials` | Korisničko ime, lozinka ili račun nisu ispravni, ili blagajnik/merchant nisu aktivni. |

### Kreiranje transakcije (`TransactionCreateFailed`)

| `code` | Značenje |
|---|---|
| `InvalidPaymentPayload` | Payload za kreiranje plaćanja nije ispravan. |
| `InvalidCashInPayload` | Payload za kreiranje cash-in transakcije nije ispravan. |
| `InvalidCashOutPayload` | Payload za kreiranje cash-out transakcije nije ispravan. |
| `PendingTransactionExists` | Blagajnik već ima otvorenu transakciju. Odgovor može sadržavati odgovarajući `PendingPayment`, `PendingCashIn` ili `PendingCashOut` i deep link. |
| `InvalidTotalAmount` | Iznos plaćanja, odnosno zbir stavki, nije veći od nule. |
| `TotalAmountMismatch` | Ukupni iznos plaćanja ne odgovara zbiru stavki. |

Kod `PendingTransactionExists` prvo provjerite `PendingPayment`, `PendingCashIn`
i `PendingCashOut` te odgovarajući deep link za nastavak otvorene transakcije.
Core API šalje upravo ovaj kod; SDK ga prosljeđuje bez preimenovanja.

### Protokol, otkazivanje i dovršavanje (`GeneralErrorReceived`)

| `code` | Značenje |
|---|---|
| `InvalidMessageFormat` | Primljena poruka nije ispravan JSON. |
| `UnsupportedMessageType` | Tip WebSocket poruke nije podržan. |
| `Unauthenticated` | Komanda zahtijeva prethodnu prijavu blagajnika. |
| `InvalidCancelPayload` | Payload za otkazivanje plaćanja, cash-in ili cash-out transakcije nije ispravan. |
| `InvalidCompletePayload` | Payload za dovršavanje cash-out transakcije nije ispravan. |
| `InvalidStornoPayload` | Storno zahtjev nema ispravan ID plaćanja. |
| `PaymentNotFound` | Traženo plaćanje nije pronađeno za blagajnika. |
| `CashInNotFound` | Traženi cash-in nije pronađen. |
| `CashOutNotFound` | Traženi cash-out nije pronađen. |
| `CashInNotYours` | Cash-in pripada drugom blagajniku. |
| `CashOutNotYours` | Cash-out pripada drugom blagajniku. |
| `CashInStatusNotPending` | Cash-in više nije na čekanju i ne može se otkazati. |
| `CashOutStatusNotPending` | Cash-out više nije na čekanju i ne može se otkazati. |
| `CashOutStatusNotPaid` | Cash-out još nije plaćen pa se ne može dovršiti. |
| `RequestFailed` | Otkazivanje plaćanja nije moguće jer plaćanje više nije u stanju `Pending` (kod može biti lokaliziran). |

### Storno plaćanja (`GeneralErrorReceived`)

| `code` | Značenje |
|---|---|
| `PaymentNotSuccessful` | Stornirati se može samo uspješno plaćanje. |
| `PaymentLedgerIncomplete` | Knjiženja izvornog plaćanja nisu potpuna. |
| `StornoExpired` | Istekao je rok od 30 minuta za storno. |
| `StornoNotFound` | Storno operacija za traženo plaćanje nije pronađena pri ponovnom pokušaju. |
| `StornoRequiresReconciliation` | Ishod bankovne operacije nije poznat; potrebno je usklađivanje s bankom prije ponovnog pokušaja. |
| `StornoNotRetryable` | Trenutno stanje storna ne dopušta ponovni pokušaj. |
| `BankStornoFailed` | Banka je odbila storno; detalj je u `message`. |
| `BankOrderAlreadyStorned` | Izvorni bankovni nalog već je storniran izvan ove operacije. |
| `SettlementMissing` | Bankovno poravnanje trgovca nedostaje ili je dvosmisleno. |
| `FeeSettlementAmbiguous` | Za naknadu postoji više od jednog aktivnog bankovnog naloga. |
| `BankOrderMissing` | Nedostaje potvrđeni broj bankovnog naloga. |

`PaymentStornoResultReceived` može prijaviti neuspjeh i bez `cashdesk.error`:
`Storno.State` tada može biti `BankRejected` ili `NeedsReconciliation`, a detalji
su u `Storno.Error` i `BankSteps[].Error`.

### Greške i dijagnostika SDK-a

Sljedeće poruke šalje SDK kroz `DiagnosticLogger`. One nisu vrijednosti serverovog
polja `code`.

| Poruka ili prefiks | Značenje i način obrade |
|---|---|
| `Receive loop faulted:` | Neočekivana greška pri prijemu. SDK zapisuje izuzetak i podiže `ConnectionClosed` sa `Status = null` i `Description = ex.Message`. |
| `Received an empty envelope from server.` | Poruka nema deserializiran envelope ili tip; SDK je ignoriše. |
| `Ignoring unsupported message type` | Server je poslao tip događaja koji SDK ne prepoznaje; SDK ignoriše poruku. Razlikuje se od serverovog odgovora `UnsupportedMessageType` na komandu klijenta. |
| `Failed to process server message:` | Neočekivana greška pri obradi primljene poruke; SDK je zapisuje i nastavlja prijem. |
| `Unable to deserialize payload for` | SDK nije mogao deserializirati payload poznatog tipa, pa događaj nije podignut; ista poruka nastaje i kada pretplatnik tokom pozvanog event callbacka baci `JsonException`, iako je SDK prethodno uspješno deserializirao payload. |
| `Server closed the connection` | Server je zatvorio WebSocket; SDK podiže `ConnectionClosed` sa statusom i opisom koji je server poslao. |

`ConnectAsync` može baciti izuzetak pri neuspješnom otvaranju veze; metode za
slanje komandi (npr. `LoginAsync` i `CreatePaymentAsync`) mogu baciti izuzetak
pri slanju ili kada klijent nije povezan. Ti izuzeci dolaze kroz pozvani `Task`,
a ne kroz događaje greške. Obradite ih oko `await` poziva:

```csharp
try
{
    await client.ConnectAsync(ct);
    await client.LoginAsync(loginRequest, ct);
}
catch (OperationCanceledException) when (ct.IsCancellationRequested)
{
    throw;
}
catch (Exception ex)
{
    logger.LogError(ex, "CashDesk veza ili slanje nije uspjelo.");
}
```

Kodovi i poruke koje dolaze iz povezanih servisa mogu se mijenjati; nepoznat
`code` zabilježite zajedno s `message` i obradite kao opću grešku.

### Obavezna polja po zahtjevima

- `CashierLoginRequest`:
  - `AccountId` - string (obavezno)
  - `UserName` - string (obavezno)
  - `Password` - string (obavezno)

- `CashDeskPaymentCreateRequest`:
  - `TotalAmount` - decimal (obavezan)
  - `Currency` - string (default `BAM`).
  - `LineItems` - `CashDeskPaymentLineItemRequest` (opcionalan)
    - `Name` - string (obavezan)
    - `UnitPrice` - decimal (obavezan)
    - `Quantity` - int (default 1)
  - `PaymentMetadata` - `CashDeskPaymentMetadata` (može biti prazna lista)
    - `Key` - string
    - `Value` - string
    - `DisplayToUser` - bool (default `false`).
- `CashDeskPaymentCancelRequest`:
  - `PaymentId` - Guid (obavezan)

- `CashDeskCashInCreateRequest`:
  - `TotalAmount` - decimal (obavezan)
  - `Currency` - string (default `BAM`).

- `CashDeskCashInCancelRequest`:
  - `CashInId` - Guid (obavezan)

- `CashDeskCashOutCreateRequest`:
  - `TotalAmount` - decimal (obavezan)
  - `Currency` - string (default `BAM`).

- `CashDeskCashOutCompleteRequest`:
  - `CashOutId` - Guid (obavezan)

- `CashDeskCashOutCancelRequest`:
  - `CashOutId` - Guid (obavezan)

### Struktura tipova

- `PaymentDetailsResponse` (server response) sadrži:
  - `Id` - Guid
  - `Amount` - decimal
  - `Currency` - string
  - `Status` - enum (`Pending`, `Successful`, `Canceled`)
  - `Location` - `LocationInfo`
    - `Name` - string
    - `Address` - string
  - `CreatedAt` - `JsonElement` (server šalje datum u ISO formatu)
  - `LineItems` (lista `PaymentLineItemResponse`)
    - `Id` - Guid
    - `Name` - string
    - `Quantity` - int
    - `UnitPrice` - decimal
    - `Amount` - decimal
  - `Metadata` (lista `PaymentMetadataResponse`)
    - `Key` - string
    - `Value` - string
    - `DisplayToUser` - bool

- `CashInDetailsResponse` (server response) sadrži:
  - `Id` - Guid
  - `Amount` - decimal
  - `Currency` - string
  - `Status` - enum (`Pending`, `Completed`, `Canceled`)
  - `Location` - `LocationInfo`
    - `Name` - string
    - `Address` - string
  - `CreatedAt` - `JsonElement` (server šalje datum u ISO formatu)

- `CashOutDetailsResponse` (server response) sadrži:
  - `Id` - Guid
  - `Amount` - decimal
  - `Currency` - string
  - `Status` - enum (`Pending`, `UserPaid`, `Completed`, `Canceled`)
  - `Location` - `LocationInfo`
    - `Name` - string
    - `Address` - string
  - `CreatedAt` - `JsonElement` (server šalje datum u ISO formatu)

Koristite ova polja direktno ili mapirajte na vlastite DTO klasse. SDK već koristi `System.Text.Json` sa `JsonNamingPolicy.CamelCase`, tako da su nazivi polja identični onome što vidite u JSON payload-ima.

## Rukovanje greškama

- Svaki poziv (`ConnectAsync`, `LoginAsync`, `CreatePaymentAsync`, `CreateCashInAsync`, `CreateCashOutAsync`, ...) prihvata
  `CancellationToken` – koristite ga za timeoute i graceful shutdown.
- U slučaju izuzetka u `ReceiveLoop` SDK poziva `ConnectionClosed` sa razlogom.
- Ako primite `CashierLoginFailed`, tipično treba ponovo pitati korisnika za
  kredencijale ili blokirati dalji rad.
- `TransactionCreateFailed` može vratiti `PendingPayment` + `PaymentDeepLink`,
  `PendingCashIn` + `CashInDeepLink` ili `PendingCashOut` + `CashOutDeepLink`,
  što vam omogućava prikaz korisniku šta je ostalo otvoreno i direktno
  usmjeravanje na odgovarajući deep link.

## Testiranje i okruženja

- **Lokalno**: pokrenite sample API na `http://localhost:5000`, podesite
  `appsettings.json` na `ws://localhost:5000/ws/cashdesk`.
- **Development**: `DOTNET_ENVIRONMENT=Development` + `appsettings.Development.json`
  gdje definišete `wss://test-api-emoney.mfsoftware.com/ws/cashdesk` ili drugi URL.
- **Production**: koristite `wss://api.totopay.ba/ws/cashdesk` (TLS) URL koji obezbjeđuje vaš API gateway;
  provjerite da li treba dodatna autentifikacija na nivou zaglavlja.
- **Automatski testovi**: možete koristiti testove iz Mikrofin.EMoney.CashDeskSdk.Tests.

## Resursi

- `Mikrofin.EMoney.CashDeskSdk.Sample` – konzolna aplikacija koja demonstrira
  sve funkcionalnosti (prijava, kreiranje uplata, praćenje događaja).
- Github repo: https://github.com/EvoltDev/Mikrofin.EMoney.CashDeskSdk/tree/main/Mikrofin.EMoney.CashDeskSdk.Sample
