# Knowledge base — .NET (C#): ASP.NET Core, Worker Service, WinForms

**Identify:** one or more `*.csproj` (+ `*.sln`); the project SDK and properties tell the
**host type** — analyze each project of the solution separately:

| Signal in `.csproj` | Host type |
|---------------------|-----------|
| `Sdk="Microsoft.NET.Sdk.Web"` | ASP.NET Core (HTTP API / web) |
| `Sdk="Microsoft.NET.Sdk.Worker"` | Worker Service (background, no HTTP) |
| `<UseWindowsForms>true</UseWindowsForms>` + `<OutputType>WinExe</OutputType>` | WinForms desktop |
| `Sdk="Microsoft.NET.Sdk"` + `<OutputType>Exe</OutputType>` | Console app |
| `Microsoft.NET.Test.Sdk` / `xunit` / `NUnit` in `PackageReference` | Test project — not shipped |

Version = `<TargetFramework>` (`net8.0`, `net9.0-windows`; `net4x` = legacy .NET Framework,
see Gotchas). Libraries = `<PackageReference Include=… Version=…>` (versions may be
centralized in `Directory.Packages.props`). App version = `<Version>` in the `.csproj`.

Covered: ASP.NET Core, Worker Service, WinForms on .NET 6–9. **Not covered:** WPF, MAUI,
Blazor, .NET Framework — extend this KB via `kb-author` before analyzing those.

## Entry points

### Process bootstrap (every host type)
- `Program.cs` — top-level statements or `static void Main`. The builder call names the host:
  `WebApplication.CreateBuilder(args)` (web), `Host.CreateApplicationBuilder()` /
  `Host.CreateDefaultBuilder(args)` (generic host / worker), `[STAThread]` +
  `ApplicationConfiguration.Initialize()` + `Application.Run(new MainForm())` (WinForms).
- Everything executed in `Main` **before** `Run` is startup logic worth documenting:
  single-instance guards, environment selection, confirmation dialogs, global exception
  handlers.
- Pre-.NET 6 layout: `Startup.cs` with `ConfigureServices` (DI) + `Configure` (pipeline,
  `app.UseEndpoints(endpoints => …)`).
- **Grep:** `WebApplication\.CreateBuilder`, `Host\.Create(Default|Application)Builder`,
  `Application\.Run\(`, `\[STAThread\]`, `static (async Task|void|int) Main`,
  `class Startup`.

### HTTP routes  <!-- ASP.NET Core only; N/A for WinForms / pure Worker -->
- **Controllers:** classes deriving `ControllerBase`/`Controller` with `[ApiController]`,
  class-level `[Route("api/[controller]")]`, action attributes
  `[HttpGet]`/`[HttpPost]`/`[HttpPut]`/`[HttpDelete]`/`[HttpPatch]` (optionally with a
  template: `[HttpGet("{id}")]`). Active only if `app.MapControllers()` is called.
- **Minimal APIs:** `app.MapGet|MapPost|MapPut|MapDelete|MapPatch("/path", handler)`,
  `app.MapMethods("/path", new[] { "GET", "POST" }, handler)`; prefix groups via
  `app.MapGroup("/prefix")` (endpoints are then mapped on the group variable).
- Route params `{id}` bind to handler/action parameters by name; body = complex-type
  parameter (`[FromBody]`), query = simple-type parameters (`[FromQuery]`).
- **Other endpoint kinds:** gRPC `app.MapGrpcService<T>()`, SignalR `app.MapHub<T>("/path")`.
- **Grep:** `\[ApiController\]`, `\[Route\(`, `\[Http(Get|Post|Put|Delete|Patch)`,
  `: ControllerBase`, `MapControllers`, `\.Map(Get|Post|Put|Delete|Patch|Methods|Group)\(`,
  `MapGrpcService`, `MapHub<`.

### Desktop UI — operator actions  <!-- WinForms; replaces HTTP routes -->
A desktop app has no network-facing surface: its entry points are **what the operator can
trigger**. Emit them in the template §6 table as `Type = UI`, `Method = <event>` (e.g.
`Click`), `Path / Trigger = <Form> → <control>`, `Handler = <method>` with `file:line`.
- Forms = classes deriving `Form` (usually `Forms/**`). Two layouts coexist: designer forms
  (`partial class` split into `X.cs` logic + `X.Designer.cs` layout) and **code-built**
  forms (`sealed class X : Form`, controls and wiring created in the constructor, no
  `Designer.cs`). Find forms by `: Form`, not by the `Designer.cs` file. Dialogs open via
  `ShowDialog(`.
- Wiring is `control.Event += Handler;` — in `InitializeComponent()` for designer forms, in
  the constructor/builder methods otherwise: `Click`, `CellDoubleClick`,
  `SelectedIndexChanged`, `ValueChanged`, `KeyDown`, menu-item `Click`. Enumerate **all**
  `+=` across every file of the form to get the complete action list; drop pure
  presentation events (`Resize`, `MouseMove`, `Paint`).
- Handlers have the signature `(object sender, EventArgs e)` (named methods, typically
  `private async void`) or are inline lambdas `(_, _) => …` — the signature grep misses
  lambdas, so reconcile it against the `+=` list. Each handler is the root of a flow:
  handler → service → repository / outbound client.
- Form lifecycle hooks: `Load`, `Shown`, `FormClosing` events or `OnLoad`/`OnShown`/
  `OnFormClosing` overrides (initial data load, shutdown guards).
- **Grep:** `: Form\b`, `partial class \w+Form`, `\.\w+ \+=` (in `*.Designer.cs`),
  `(async )?void \w+\(object\??\s+\w+, \w*EventArgs`, `ShowDialog\(`,
  `protected override void On\w+\(`.

### Messaging / async
- **RabbitMQ.Client** (check the package major — the API was rewritten in 7.x):
  - 7.x (async-only): `ConnectionFactory.CreateConnectionAsync`, `CreateChannelAsync`,
    `IChannel`; push consumer = `AsyncEventingBasicConsumer` (`IAsyncBasicConsumer`) +
    `BasicConsumeAsync`; **pull** = `BasicGetAsync`; publish = `BasicPublishAsync`;
    ack/reject = `BasicAckAsync` / `BasicNackAsync`; topology = `QueueDeclareAsync`,
    `QueueBindAsync`.
  - ≤ 6.x: `IModel` (renamed `IChannel` in 7), `CreateModel()`, `EventingBasicConsumer`,
    `BasicConsume`, `BasicGet`, `BasicPublish`, `BasicAck`.
- Record for every queue: name (often from config, not a literal), direction, ack mode
  (`autoAck`), batch/`multiple` acks, requeue policy on failure.
- Other buses/brokers — detect by `PackageReference` (`MassTransit`, `Confluent.Kafka`,
  `Azure.Messaging.ServiceBus`, `NServiceBus`) and fetch their conventions via context7;
  this KB does not carry their markers.
- In-process async: `Task.Run(`, `Parallel.ForEachAsync`, `SemaphoreSlim` (concurrency
  limits), `IProgress<T>` (progress to UI), `CancellationTokenSource` (operator cancel).
- **Grep:** `IChannel\b`, `IModel\b`, `ConnectionFactory`, `Basic(Get|Consume|Publish|Ack|Nack|Reject)(Async)?\(`,
  `EventingBasicConsumer`, `Queue(Declare|Bind)(Async)?\(`, `Task\.Run\(`, `SemaphoreSlim`.

### Scheduled / lifecycle
- **Hosted services** (web + worker): class deriving `BackgroundService`
  (`ExecuteAsync(CancellationToken)` = whole lifetime, usually a `while` loop with
  `PeriodicTimer` / `Task.Delay`) or implementing `IHostedService`
  (`StartAsync`/`StopAsync`); registered with `AddHostedService<T>()`.
- **Timers:** `System.Windows.Forms.Timer` (`Tick`, runs on the UI thread),
  `System.Timers.Timer` (`Elapsed`), `System.Threading.Timer`, `PeriodicTimer`
  (`WaitForNextTickAsync`).
- Scheduling libraries — detect by `PackageReference` (`Quartz`, `Hangfire`) and fetch
  conventions via context7.
- Desktop lifecycle: `Application.ThreadException`, `AppDomain.CurrentDomain.UnhandledException`,
  `FormClosing`; single-instance guard via named `Mutex`.
- **If none of these markers hit** in a desktop/console app, there is **no in-process
  scheduler**: cadence is the operator (or an external Windows Task Scheduler / cron). Say
  so explicitly in the doc — it is an operational dependency, not an omission.
- **Grep:** `: BackgroundService`, `IHostedService`, `AddHostedService`, `PeriodicTimer`,
  `\.Tick \+=`, `\.Elapsed \+=`, `new (System\.\w+\.)*Timer\(`, `ThreadException`,
  `UnhandledException`, `Mutex`.

## Auth & security
- **ASP.NET Core (inbound):** schemes registered by `AddAuthentication().AddJwtBearer(…)`
  (or cookies/OpenID Connect); policies by `AddAuthorization(…)` /
  `AddAuthorizationBuilder()`; pipeline needs `UseAuthentication()` + `UseAuthorization()`.
  Per endpoint: `[Authorize]`, `[Authorize(Policy = "…")]`, `[Authorize(Roles = "…")]`,
  `[AllowAnonymous]` on controllers/actions (and on minimal-API lambdas);
  `.RequireAuthorization("policy")` / `.AllowAnonymous()` on minimal endpoints, groups,
  gRPC services. A **fallback policy** (`SetFallbackPolicy` / `options.FallbackPolicy`)
  secures every endpoint that carries no metadata.
- **WinForms / Worker (no inbound auth):** the security boundary is the OS user who runs
  the process plus the credentials in its config. Document instead: (1) **outbound**
  credentials — headers set via `DefaultRequestHeaders` or `request.Headers.Add(…)`,
  connection strings, broker user; (2) **safety gates** in code — environment selection
  (prod vs test), confirmation dialogs before destructive/production actions.
- Map each entry point's guard to the `Auth` column of template §6 (for UI actions: the
  gate that precedes it, or `operator (OS user)`).
- **Grep:** `AddAuthentication`, `AddJwtBearer`, `AddAuthorization`, `UseAuthorization`,
  `\[Authorize`, `\[AllowAnonymous\]`, `RequireAuthorization`, `FallbackPolicy`,
  `DefaultRequestHeaders`, `Headers\.Add\(`, `AuthenticationHeaderValue`.

## Data access
- **EF Core** (`Microsoft.EntityFrameworkCore.*`): a class deriving `DbContext` with
  `DbSet<T>` properties = the model; mapping in `OnModelCreating` /
  `IEntityTypeConfiguration<T>`; registered by `AddDbContext` / `AddDbContextPool`
  (`UseNpgsql`, `UseSqlServer`). Schema history = `Migrations/**` + `*ModelSnapshot.cs`.
  Raw SQL escapes: `FromSql`, `ExecuteSql`.
- **Dapper** (`Dapper` + an ADO.NET provider such as `Npgsql`): no model, no generated
  migrations — **SQL is inline in repository classes** (`QueryAsync<T>`,
  `QueryFirstOrDefaultAsync<T>`, `ExecuteAsync`, `ExecuteScalarAsync` on
  `NpgsqlConnection`/`SqlConnection`). The schema for template §10 must be assembled from
  hand-written `*.sql` migration scripts and the SQL strings; POCOs under `Models/**` are
  row shapes, not the schema.
- Table names inside SQL strings reveal **cross-service shared-DB reads** (tables owned by
  another service) — list them as integrations, not as this service's data model.
- Transactions: `BeginTransactionAsync` / `TransactionScope` mark atomic units.
- **Grep:** `: DbContext`, `DbSet<`, `AddDbContext`, `OnModelCreating`, `ModelSnapshot`,
  `(Query|QueryFirstOrDefault|QuerySingle|Execute|ExecuteScalar)Async`,
  `Npgsql(Connection|DataSource)`, `SqlConnection`, `BeginTransaction`, `FROM \w+`, `JOIN \w+`.

## Config & integrations
- **Config:** `appsettings.json` + `appsettings.{Environment}.json`, environment variables
  (`ASPNETCORE_ENVIRONMENT` / `DOTNET_ENVIRONMENT`), bound via the options pattern
  (`Configure<T>(config.GetSection("X"))`, `IOptions<T>`). Desktop apps often build config
  **by hand** — `new ConfigurationBuilder().AddJsonFile(<name>).Build().Get<T>()` — with
  custom file names and their own environment switch (CLI arg, env var, compile-time
  default); read that loader instead of assuming the conventions above.
- The `.csproj` shows what ships next to the exe: `<None Update|Include … CopyToOutputDirectory>`
  (config, SQL scripts), `<EmbeddedResource>`; `*.example.json` files document config shape
  when real configs are git-ignored.
- **Outbound HTTP:** `IHttpClientFactory` with named/typed clients
  (`AddHttpClient("name", …)`, `AddHttpClient<TClient>(…)`), or a directly constructed
  `new HttpClient { BaseAddress = … }`. Calls: `GetAsync`, `PostAsync`, `SendAsync` with
  `HttpRequestMessage`. Base URL and timeouts normally come from config.
- **Wire contracts:** DTO properties annotated `[JsonProperty("name")]` (Newtonsoft.Json)
  or `[JsonPropertyName("name")]` (System.Text.Json) are the exact field names of the
  external API — use them for payload tables.
- **File exchange:** `File.WriteAll*`, `File.Move`, `Directory.GetFiles`,
  `FileSystemWatcher`, `ZipFile` — file-drop integrations (folders are config values).
- **Grep:** `AddJsonFile`, `GetSection`, `Configure<`, `IOptions<`, `GetEnvironmentVariable`,
  `IHttpClientFactory`, `AddHttpClient`, `new HttpClient`, `BaseAddress`,
  `(Get|Post|Put|Delete|Send)Async\(`, `\[JsonProperty(Name)?\(`, `File\.(WriteAll|ReadAll|Move|Copy)`,
  `Directory\.(GetFiles|EnumerateFiles)`.

## Gotchas
- **Route assembly:** final path = `UsePathBase` prefix + nested `MapGroup` prefixes (or
  class `[Route]`) + method template; `[controller]`/`[action]` tokens expand to the class
  name without the `Controller` suffix / the method name.
- **Middleware order** in `Program.cs` is behaviour: an endpoint mapped without
  `UseAuthorization` in the pipeline, or a fallback policy, changes the effective `Auth`.
- **`ImplicitUsings`** hides `using` lines — grep for type names, not namespaces; bare
  `Timer` is ambiguous (Forms vs Timers vs Threading).
- **`partial class`**: a form's logic is spread over `X.cs`, `X.Designer.cs` and sometimes
  further partial files — collect all parts before describing a screen.
- **No DI in small desktop apps**: services are `new`-ed inside forms/services. Trace
  constructors and field initializers instead of looking for a container registration.
- **`async void` handlers**: unhandled exceptions surface in `Application.ThreadException`;
  re-entrancy is prevented only by disabling controls — note which buttons act as the lock
  and where `CancellationTokenSource` allows aborting.
- **Pull consumers** (`BasicGet`) are not subscribers: messages are taken only when the
  operator (or a timer) triggers the fetch; between runs the queue accumulates. Document
  the trigger and the ack point (per message vs batch `multiple: true`).
- **Conditional compilation**: `#if SYMBOL` + `<DefineConstants>` / custom MSBuild
  properties in the `.csproj` make behaviour differ per build configuration (e.g. default
  environment Debug→test, Release→prod). Read the `.csproj` conditions.
- **Linked files**: `<None Include="..\x">` / `<EmbeddedResource Include="..\y">` pull in
  files outside the project folder — the repo root may hold runtime assets.
- **Solution ≠ deliverable**: release scripts usually publish one project; test projects and
  tooling in the `.sln` are not shipped. Check `scripts/**` / CI for the publish target.
- **Legacy .NET Framework** (`net4x`, `packages.config`, `Global.asax`, `web.config`,
  `App.config`) follows different conventions — out of scope for this KB.
