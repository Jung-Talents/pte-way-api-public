# .NET 8 Architecture Reference

## Overview

This document is the primary .NET implementation reference for the PTE Way API. It covers the solution structure, project dependencies, all NuGet packages, EF Core setup, Program.cs bootstrap pipeline, SignalR hub contract, configuration schema, secrets management, migrations workflow, and deployment notes.

---

## Solution Structure

```
PteWay.Api/                              ← Solution root
├── PteWay.Api.sln
│
├── src/
│   ├── PteWay.Domain/                   ← Layer 1: Domain (no external dependencies)
│   │   ├── Entities/
│   │   │   ├── User.cs
│   │   │   ├── Chat.cs
│   │   │   ├── Groups.cs
│   │   │   ├── Test.cs
│   │   │   ├── UserTest.cs
│   │   │   ├── UserTestResult.cs
│   │   │   ├── UserTestSectional.cs
│   │   │   ├── UserTestResultSectional.cs
│   │   │   ├── Question.cs
│   │   │   ├── QuestionSectionalSpeaking.cs
│   │   │   ├── QuestionSectionalWriting.cs
│   │   │   ├── QuestionSectionalReading.cs
│   │   │   ├── QuestionSectionalListening.cs
│   │   │   ├── TokenPackage.cs
│   │   │   ├── MockTokenPackage.cs
│   │   │   ├── Cart.cs
│   │   │   ├── Coupon.cs
│   │   │   ├── Purchase.cs
│   │   │   ├── PurchasedBundle.cs
│   │   │   ├── UserProgress.cs
│   │   │   ├── PracticeResults.cs
│   │   │   ├── Institute.cs
│   │   │   ├── InstituteUser.cs
│   │   │   ├── InstituteJoin.cs
│   │   │   ├── Affiliation.cs
│   │   │   ├── AffiliateUser.cs
│   │   │   ├── AffiliationLeads.cs
│   │   │   ├── SubscriptionPlanInstitute.cs
│   │   │   ├── YoutubeVideoType.cs
│   │   │   ├── YoutubeVideos.cs
│   │   │   ├── Storage.cs
│   │   │   ├── Blog.cs
│   │   │   ├── Broadcast.cs
│   │   │   └── Notification.cs
│   │   ├── Enums/
│   │   │   ├── TokenPackageType.cs      (Trial, Standard, VIP)
│   │   │   ├── PteSection.cs            (Speaking, Writing, Reading, Listening)
│   │   │   ├── InstituteJoinStatus.cs   (Pending, Approved, Rejected)
│   │   │   └── PurchaseStatus.cs        (Active, Expired, Cancelled)
│   │   └── Common/
│   │       └── BaseEntity.cs            (id, created_at)
│
│   ├── PteWay.Application/              ← Layer 2: Use Cases
│   │   ├── Common/
│   │   │   ├── ApiResponse.cs           ← { success, message, data } envelope
│   │   │   ├── PaginatedResult.cs
│   │   │   └── Exceptions/
│   │   │       ├── NotFoundException.cs
│   │   │       ├── UnauthorizedException.cs
│   │   │       └── ValidationException.cs
│   │   ├── Interfaces/
│   │   │   ├── Repositories/
│   │   │   │   ├── IUserRepository.cs
│   │   │   │   ├── IChatRepository.cs
│   │   │   │   ├── ITestRepository.cs
│   │   │   │   └── ... (one per aggregate)
│   │   │   └── Services/
│   │   │       ├── IStorageService.cs
│   │   │       ├── IEmailService.cs
│   │   │       ├── IStripePaymentService.cs
│   │   │       └── IPayPalPaymentService.cs
│   │   ├── Features/                    ← MediatR commands and queries per module
│   │   │   ├── Auth/Commands/Login/
│   │   │   │   ├── LoginCommand.cs
│   │   │   │   ├── LoginCommandHandler.cs
│   │   │   │   └── LoginCommandValidator.cs
│   │   │   ├── Auth/Commands/Register/
│   │   │   ├── Auth/Commands/SocialLogin/
│   │   │   ├── Auth/Commands/Logout/
│   │   │   ├── Users/Queries/GetProfile/
│   │   │   ├── Users/Commands/UpdateProfile/
│   │   │   ├── Users/Commands/ChangePassword/
│   │   │   ├── Practice/Queries/
│   │   │   ├── MockTest/Queries/
│   │   │   ├── SectionalTest/Queries/
│   │   │   ├── Cart/Commands/
│   │   │   ├── Shop/Queries/
│   │   │   ├── Stripe/Commands/
│   │   │   ├── PayPal/Commands/
│   │   │   ├── Purchase/Queries/
│   │   │   ├── Chat/Queries/
│   │   │   ├── TestHistory/Queries/
│   │   │   ├── Performance/Queries/
│   │   │   ├── Institutional/Commands/
│   │   │   └── Media/Queries/
│   │   └── Mappings/
│   │       └── MappingProfile.cs        ← AutoMapper profiles
│
│   ├── PteWay.Infrastructure/           ← Layer 3: Infrastructure
│   │   ├── Persistence/
│   │   │   ├── AppDbContext.cs
│   │   │   ├── Migrations/
│   │   │   ├── Repositories/
│   │   │   │   ├── UserRepository.cs
│   │   │   │   ├── ChatRepository.cs
│   │   │   │   └── ... (implements IXRepository)
│   │   │   └── Configurations/          ← EF Core Fluent API
│   │   │       ├── UserConfiguration.cs
│   │   │       ├── InstituteUserConfiguration.cs
│   │   │       └── ...
│   │   ├── Services/
│   │   │   ├── S3StorageService.cs
│   │   │   ├── EmailService.cs
│   │   │   ├── StripePaymentService.cs
│   │   │   ├── PayPalPaymentService.cs
│   │   │   └── DailyTokenHostedService.cs
│   │   ├── Identity/
│   │   │   └── JwtTokenGenerator.cs
│   │   └── DependencyInjection.cs
│
│   └── PteWay.API/                      ← Layer 4: Presentation
│       ├── Controllers/
│       │   ├── AuthController.cs
│       │   ├── UsersController.cs
│       │   ├── PracticeController.cs
│       │   ├── MockTestController.cs
│       │   ├── SectionalTestController.cs
│       │   ├── CartController.cs
│       │   ├── ShopController.cs
│       │   ├── StripeController.cs
│       │   ├── PayPalController.cs
│       │   ├── PurchaseController.cs
│       │   ├── ChatController.cs
│       │   ├── TestHistoryController.cs
│       │   ├── PerformanceController.cs
│       │   ├── InstitutionalController.cs
│       │   └── MediaController.cs
│       ├── Hubs/
│       │   └── ChatHub.cs               ← SignalR real-time hub
│       ├── Middleware/
│       │   └── ExceptionHandlingMiddleware.cs
│       ├── appsettings.json
│       ├── appsettings.Development.json
│       ├── appsettings.Staging.json
│       ├── appsettings.Production.json
│       └── Program.cs
│
└── tests/
    ├── PteWay.Application.UnitTests/
    ├── PteWay.Infrastructure.IntegrationTests/
    └── PteWay.API.FunctionalTests/
```

---

## Project Dependencies

```
PteWay.API → PteWay.Application → PteWay.Domain
PteWay.Infrastructure → PteWay.Application → PteWay.Domain
```

`PteWay.Domain` has zero external NuGet dependencies.

---

## NuGet Packages

### PteWay.API

```xml
<PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.*" />
<PackageReference Include="Microsoft.AspNetCore.SignalR" Version="8.*" />
<PackageReference Include="Swashbuckle.AspNetCore" Version="6.*" />
<PackageReference Include="Serilog.AspNetCore" Version="8.*" />
<PackageReference Include="Serilog.Sinks.Console" Version="5.*" />
<PackageReference Include="Serilog.Sinks.File" Version="5.*" />
<PackageReference Include="AspNetCoreRateLimit" Version="5.*" />
<PackageReference Include="NWebsec.AspNetCore.Middleware" Version="3.*" />
```

### PteWay.Application

```xml
<PackageReference Include="MediatR" Version="12.*" />
<PackageReference Include="FluentValidation.DependencyInjectionExtensions" Version="11.*" />
<PackageReference Include="AutoMapper.Extensions.Microsoft.DependencyInjection" Version="12.*" />
```

### PteWay.Infrastructure

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.*" />
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="8.*" />
<PackageReference Include="Pomelo.EntityFrameworkCore.MySql" Version="8.*" />
<PackageReference Include="AWSSDK.S3" Version="3.*" />
<PackageReference Include="Stripe.net" Version="45.*" />
<PackageReference Include="MailKit" Version="4.*" />
<PackageReference Include="Google.Apis.Auth" Version="1.*" />
<PackageReference Include="BCrypt.Net-Next" Version="4.*" />
<PackageReference Include="Microsoft.AspNetCore.Diagnostics.HealthChecks" Version="8.*" />
```

---

## EF Core DbContext

```csharp
// PteWay.Infrastructure/Persistence/AppDbContext.cs
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    // Auth / Users
    public DbSet<User> Users { get; set; }
    public DbSet<Notification> Notifications { get; set; }

    // Chat
    public DbSet<Chat> Chats { get; set; }
    public DbSet<Groups> Groups { get; set; }
    public DbSet<Broadcast> Broadcasts { get; set; }

    // Testing
    public DbSet<Test> Tests { get; set; }
    public DbSet<UserTest> UserTests { get; set; }
    public DbSet<UserTestResult> UserTestResults { get; set; }
    public DbSet<UserTestSectional> UserTestSectionals { get; set; }
    public DbSet<UserTestResultSectional> UserTestResultSectionals { get; set; }

    // Questions
    public DbSet<Question> Questions { get; set; }
    public DbSet<QuestionSectionalSpeaking> QuestionsSectionalSpeaking { get; set; }
    public DbSet<QuestionSectionalWriting> QuestionsSectionalWriting { get; set; }
    public DbSet<QuestionSectionalReading> QuestionsSectionalReading { get; set; }
    public DbSet<QuestionSectionalListening> QuestionsSectionalListening { get; set; }

    // Progress
    public DbSet<UserProgress> UserProgress { get; set; }
    public DbSet<PracticeResults> PracticeResults { get; set; }

    // Shop / Payments
    public DbSet<TokenPackage> TokenPackages { get; set; }
    public DbSet<MockTokenPackage> MockTokenPackages { get; set; }
    public DbSet<Cart> Carts { get; set; }
    public DbSet<Coupon> Coupons { get; set; }
    public DbSet<Purchase> Purchases { get; set; }
    public DbSet<PurchasedBundle> PurchasedBundles { get; set; }

    // Institutional
    public DbSet<Institute> Institutes { get; set; }
    public DbSet<InstituteUser> InstituteUsers { get; set; }
    public DbSet<InstituteJoin> InstituteJoins { get; set; }
    public DbSet<Affiliation> Affiliations { get; set; }
    public DbSet<AffiliateUser> AffiliateUsers { get; set; }
    public DbSet<AffiliationLeads> AffiliationLeads { get; set; }
    public DbSet<SubscriptionPlanInstitute> SubscriptionPlansInstitute { get; set; }

    // Media / Content
    public DbSet<YoutubeVideoType> YoutubeVideoTypes { get; set; }
    public DbSet<YoutubeVideos> YoutubeVideos { get; set; }
    public DbSet<Storage> Storages { get; set; }
    public DbSet<Blog> Blogs { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.ApplyConfigurationsFromAssembly(Assembly.GetExecutingAssembly());
    }
}
```

---

## Program.cs Bootstrap Order

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. Logging
builder.Host.UseSerilog((ctx, config) => config
    .ReadFrom.Configuration(ctx.Configuration)
    .WriteTo.Console()
    .WriteTo.File("logs/pteway-.log", rollingInterval: RollingInterval.Day));

// 2. Database
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseMySql(
        builder.Configuration.GetConnectionString("Default"),
        ServerVersion.AutoDetect(builder.Configuration.GetConnectionString("Default")),
        o => o.EnableRetryOnFailure(3)));

// 3. CQRS
builder.Services.AddMediatR(cfg =>
    cfg.RegisterServicesFromAssembly(typeof(LoginCommandHandler).Assembly));

// 4. Validation
builder.Services.AddValidatorsFromAssembly(typeof(LoginCommandValidator).Assembly);

// 5. Mapping
builder.Services.AddAutoMapper(typeof(MappingProfile).Assembly);

// 6. Authentication / Authorisation
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Secret"]!))
        };
        options.Events = new JwtBearerEvents
        {
            OnTokenValidated = async ctx =>
            {
                var validator = ctx.HttpContext.RequestServices
                    .GetRequiredService<IDbTokenValidationService>();
                if (!await validator.ValidateAsync(ctx))
                    ctx.Fail("Token revoked");
            }
        };
    });
builder.Services.AddAuthorization();

// 7. SignalR
builder.Services.AddSignalR();

// 8. Infrastructure services
builder.Services.AddScoped<IStorageService, S3StorageService>();
builder.Services.AddScoped<IEmailService, EmailService>();
builder.Services.AddScoped<IStripePaymentService, StripePaymentService>();
builder.Services.AddScoped<IPayPalPaymentService, PayPalPaymentService>();
builder.Services.AddHostedService<DailyTokenHostedService>();

// 9. Repositories
builder.Services.AddScoped<IUserRepository, UserRepository>();
builder.Services.AddScoped<IChatRepository, ChatRepository>();
// ... all other repositories

// 10. HTTP clients
builder.Services.AddHttpClient("PayPal", client =>
    client.BaseAddress = new Uri(builder.Configuration["PayPal:BaseUrl"]!));

// 11. Rate limiting
builder.Services.AddMemoryCache();
builder.Services.Configure<IpRateLimitOptions>(
    builder.Configuration.GetSection("RateLimit"));
builder.Services.AddSingleton<IIpPolicyStore, MemoryCacheIpPolicyStore>();
builder.Services.AddSingleton<IRateLimitCounterStore, MemoryCacheRateLimitCounterStore>();
builder.Services.AddSingleton<IRateLimitConfiguration, RateLimitConfiguration>();
builder.Services.AddInMemoryRateLimiting();

// 12. CORS
var origins = builder.Configuration
    .GetSection("Cors:AllowedOrigins").Get<string[]>() ?? [];
builder.Services.AddCors(opt =>
    opt.AddPolicy("PteWayPolicy", policy =>
        policy.WithOrigins(origins)
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials()));

// 13. Swagger (disabled in production)
if (!builder.Environment.IsProduction())
{
    builder.Services.AddEndpointsApiExplorer();
    builder.Services.AddSwaggerGen(c =>
    {
        c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
        {
            In = ParameterLocation.Header,
            Description = "JWT Bearer token",
            Name = "Authorization",
            Type = SecuritySchemeType.Http,
            Scheme = "bearer"
        });
        c.AddSecurityRequirement(new OpenApiSecurityRequirement { ... });
    });
}

// 14. Controllers + Health
builder.Services.AddControllers();
builder.Services.AddHealthChecks()
    .AddMySql(builder.Configuration.GetConnectionString("Default")!);

var app = builder.Build();

// ── Middleware pipeline (order is critical) ──────────────────────────────────
app.UseMiddleware<ExceptionHandlingMiddleware>();  // must be first
app.UseSerilogRequestLogging();
app.UseIpRateLimiting();

if (!app.Environment.IsProduction())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

// Security headers (NWebsec — equivalent of helmet)
app.UseXContentTypeOptions();
app.UseXfo(options => options.Deny());
app.UseXXssProtection(options => options.EnabledWithBlockMode());
app.UseHsts(options => options.MaxAge(days: 365).IncludeSubdomains());

app.UseCors("PteWayPolicy");
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.MapHub<ChatHub>("/hubs/chat");
app.MapHealthChecks("/healthcheck");

app.Run();
```

---

## Standard Response Envelope

```csharp
// PteWay.Application/Common/ApiResponse.cs
public class ApiResponse<T>
{
    public bool Success { get; init; }
    public string Message { get; init; } = string.Empty;
    public T? Data { get; init; }

    public static ApiResponse<T> Ok(T data, string message = "Success")
        => new() { Success = true, Message = message, Data = data };

    public static ApiResponse<object> Fail(string message)
        => new ApiResponse<object> { Success = false, Message = message };
}
```

All unhandled exceptions are caught by `ExceptionHandlingMiddleware` and serialized into the same `{ success: false, message, data: null }` shape.

---

## SignalR Hub

```csharp
// PteWay.API/Hubs/ChatHub.cs
[Authorize]
public class ChatHub : Hub
{
    public override async Task OnConnectedAsync()
    {
        var userId = GetUserId();
        await _userRepo.SetOnlineStatusAsync(userId, online: true);
        await Clients.All.SendAsync("UserOnline", userId);
        await base.OnConnectedAsync();
    }

    public override async Task OnDisconnectedAsync(Exception? ex)
    {
        var userId = GetUserId();
        await _userRepo.SetOnlineStatusAsync(userId, online: false);
        await Clients.All.SendAsync("UserOffline", userId);
        await base.OnDisconnectedAsync(ex);
    }

    public async Task SendGroupMessage(string message)
    {
        var saved = await _chatRepo.SaveGroupMessageAsync(GetUserId(), message);
        await Clients.All.SendAsync("ReceiveGroupMessage", saved);
    }

    public async Task SendPrivateMessage(int receiverId, string message)
    {
        var saved = await _chatRepo.SavePrivateMessageAsync(GetUserId(), receiverId, message);
        await Clients.User(receiverId.ToString()).SendAsync("ReceivePrivateMessage", saved);
        await Clients.Caller.SendAsync("ReceivePrivateMessage", saved);
    }

    private int GetUserId()
        => int.Parse(Context.UserIdentifier ?? "0");
}
```

**Hub endpoint:** `wss://api.pteway.com/hubs/chat`
**JS client package:** `@microsoft/signalr`

---

## appsettings Schema

```json
// appsettings.json (committed — non-secret defaults)
{
  "Logging": { "LogLevel": { "Default": "Information" } },
  "AllowedHosts": "*",
  "Cors": { "AllowedOrigins": [] },
  "RateLimit": { "WindowSeconds": 300, "MaxRequests": 1000 },
  "Jwt": {
    "Issuer": "pteway-api",
    "Audience": "pteway-clients",
    "ExpiryHours": 72
  },
  "AWS": { "Region": "ap-southeast-2", "BucketName": "" },
  "PayPal": { "BaseUrl": "https://api-m.paypal.com" },
  "Tokens": { "DailyAllocation": 50, "DailyMaxCap": 200 },
  "Email": { "FromName": "PTE Way", "FromAddress": "noreply@pteway.com" }
}

// appsettings.Development.json
{
  "ConnectionStrings": {
    "Default": "Server=localhost;Database=pteway_dev;User=root;Password=secret;"
  },
  "Cors": {
    "AllowedOrigins": ["http://localhost:3000", "http://localhost:5173"]
  },
  "PayPal": { "BaseUrl": "https://api-m.sandbox.paypal.com" }
}

// appsettings.Staging.json
{
  "Cors": { "AllowedOrigins": ["https://staging.pteway.com"] },
  "PayPal": { "BaseUrl": "https://api-m.sandbox.paypal.com" }
}

// appsettings.Production.json
{
  "Cors": {
    "AllowedOrigins": [
      "https://pteway.com",
      "https://www.pteway.com",
      "capacitor://localhost",
      "ionic://localhost"
    ]
  },
  "PayPal": { "BaseUrl": "https://api-m.paypal.com" }
}
```

### Secrets (never committed)

| Secret key | Description |
|---|---|
| `ConnectionStrings:Default` | MySQL connection string (staging/prod) |
| `Jwt:Secret` | JWT signing key |
| `AWS:AccessKeyId` | AWS access key |
| `AWS:SecretAccessKey` | AWS secret key |
| `AWS:CloudFrontUrl` | CDN base URL for S3 assets |
| `Stripe:SecretKey` | Stripe secret API key |
| `PayPal:ClientId` | PayPal app client ID |
| `PayPal:ClientSecret` | PayPal app client secret |
| `Google:ClientId` | Google OAuth client ID |
| `Email:SmtpHost` | SMTP server host |
| `Email:SmtpPassword` | SMTP authentication password |

**Development:** `dotnet user-secrets set "Jwt:Secret" "your-dev-secret"`
**Staging / Production:** Inject as environment variables (e.g., `JWT__SECRET`, `AWS__ACCESSKEYID`)

---

## Migrations Workflow

```bash
# Create initial migration
dotnet ef migrations add InitialCreate \
  --project src/PteWay.Infrastructure \
  --startup-project src/PteWay.API

# Apply to local dev database
dotnet ef database update \
  --project src/PteWay.Infrastructure \
  --startup-project src/PteWay.API

# Add subsequent migration
dotnet ef migrations add AddNewFeature \
  --project src/PteWay.Infrastructure \
  --startup-project src/PteWay.API

# Generate idempotent SQL script for staging/production
dotnet ef migrations script --idempotent \
  --project src/PteWay.Infrastructure \
  --startup-project src/PteWay.API \
  --output ./migrations/latest.sql
```

Staging and production deployments apply migrations via the generated SQL script in the CI/CD pipeline — never run `dotnet ef database update` directly against production.

---

## Daily Token Background Job

```csharp
// PteWay.Infrastructure/Services/DailyTokenHostedService.cs
public class DailyTokenHostedService : BackgroundService
{
    private readonly IServiceProvider _services;

    public DailyTokenHostedService(IServiceProvider services)
        => _services = services;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            using var scope = _services.CreateScope();
            var userRepo = scope.ServiceProvider.GetRequiredService<IUserRepository>();
            await userRepo.AllocateDailyTokensAsync(stoppingToken);

            // Wait until next midnight UTC
            var now = DateTime.UtcNow;
            var nextRun = now.Date.AddDays(1);
            await Task.Delay(nextRun - now, stoppingToken);
        }
    }
}
```

Registered in `Program.cs`:
```csharp
builder.Services.AddHostedService<DailyTokenHostedService>();
```

---

## Technology Mapping Reference

| Concern | NestJS (dropped) | .NET 8 |
|---|---|---|
| Framework | NestJS 10 + Express | ASP.NET Core 8 Web API |
| Language | TypeScript | C# 12 |
| ORM | TypeORM | EF Core 8 + Pomelo MySQL |
| DI | NestJS IoC | ASP.NET Core DI |
| Validation | class-validator | FluentValidation 11 |
| JWT | @nestjs/jwt | JwtBearer middleware |
| Google OAuth | Manual axios verify | Google.Apis.Auth |
| Password | CryptoJS MD5 | BCrypt.Net-Next |
| Guards | AuthGuard | `[Authorize]` attribute |
| Object mapping | Manual | AutoMapper |
| CQRS | Manual services | MediatR 12 |
| Security headers | helmet | NWebsec |
| Rate limiting | express-rate-limit | AspNetCoreRateLimit |
| File uploads | Multer | IFormFile (built-in) |
| AWS S3 | @aws-sdk/client-s3 | AWSSDK.S3 |
| Email | nodemailer | MailKit |
| Stripe | stripe npm | Stripe.net |
| PayPal | Manual axios | IHttpClientFactory |
| WebSockets | HTTP polling | SignalR |
| API docs | @nestjs/swagger | Swashbuckle (Swagger UI) |
| Logging | winston | Serilog |
| Config | .env + @nestjs/config | appsettings.json + env vars |
| Background jobs | Inline / cron | BackgroundService |
| Migrations | TypeORM migrations | `dotnet ef migrations` |

---

## Implementation Phases

| Phase | Scope | Weeks |
|---|---|---|
| 1 — Foundation | Solution setup, Domain entities, EF Core DbContext, migrations, ApiResponse envelope, Program.cs pipeline | 1–2 |
| 2 — Auth + Users | Login, Register, SocialLogin (Google.Apis.Auth), Logout, Profile, ChangePassword, S3 upload, MailKit email | 2–3 |
| 3 — Testing Features | Practice (4 sections), Mock Test, Sectional Test, DailyTokenHostedService | 3–5 |
| 4 — E-Commerce | Shop, Cart, Stripe.net, PayPal (IHttpClientFactory), Purchase history | 5–7 |
| 5 — Chat + Analytics | ChatController (REST) + SignalR ChatHub, TestHistory, Performance dashboards | 7–9 |
| 6 — Institutional + Media | Institute, Affiliate, YouTube, Blog, CMS | 9–10 |
| 7 — Hardening | Health checks, Swagger JWT, unit tests, integration tests, Docker | 10–11 |

---

## Verification Checklist

- [ ] `dotnet build` — zero errors across all 4 projects
- [ ] `dotnet ef database update` — migrations apply cleanly to dev MySQL
- [ ] `dotnet test` — unit tests pass for all Application layer handlers
- [ ] Swagger UI at `/swagger` — all endpoints listed with JWT bearer lock
- [ ] `POST /login` — returns `{ success: true, data: { token, user } }`
- [ ] `POST /logout` — invalidates token; subsequent requests return 401
- [ ] SignalR connection to `/hubs/chat` succeeds from browser
- [ ] `SendGroupMessage` hub method → `ReceiveGroupMessage` event received by all clients
- [ ] Profile image upload → file appears in S3 bucket at `userprofile/` path
- [ ] Stripe test payment → tokens credited to user account
- [ ] PayPal sandbox order creation → `orderId` returned; order confirmable
- [ ] `/healthcheck` returns `{ status: "Healthy" }`
