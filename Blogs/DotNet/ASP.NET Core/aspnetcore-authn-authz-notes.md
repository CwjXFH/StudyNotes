# ASP.NET Core 认证与授权体系梳理

> 适用版本：.NET 8 / 9 / 10 的 ASP.NET Core。涉及版本差异的地方会单独标注。
> 示例代码为说明用的最小写法，省略了无关的 using 和配置。

## 1. 先把概念分清

| | 认证 Authentication | 授权 Authorization |
|---|---|---|
| 回答的问题 | 你是谁 | 你能不能做这件事 |
| 产物 | `HttpContext.User`（`ClaimsPrincipal`） | 通过 / 不通过 |
| 注册服务 | `AddAuthentication()` | `AddAuthorization()` |
| 中间件 | `UseAuthentication()` | `UseAuthorization()` |
| 失败动作 | `Challenge` → 通常 401 | `Forbid` → 通常 403 |

常见误解：`UseAuthorization()` 做的是**授权**，不是身份认证。两个中间件各管一段，授权依赖认证已经把用户填进 `HttpContext.User`。

### 1.1 身份模型：Claim、ClaimsIdentity、ClaimsPrincipal

```
ClaimsPrincipal（HttpContext.User）
 ├─ ClaimsIdentity #1（例如来自 JWT，AuthenticationType = "Bearer"）
 │    ├─ Claim(type="sub",   value="123")
 │    ├─ Claim(type="email", value="a@b.com")
 │    └─ Claim(type="role",  value="Admin")
 └─ ClaimsIdentity #2（可选，例如 claims transformation 补充的）
```

- **Claim**：关于用户的一条声明，键值对加签发者等信息。
- **ClaimsIdentity**：一组 claim。`IsAuthenticated` 取决于 `AuthenticationType` 是否非空，所以手工构造 identity 时忘了传 authenticationType，会得到“未认证”的用户。
- **ClaimsPrincipal**：一个或多个 identity 的集合。
- `NameClaimType` / `RoleClaimType` 决定 `Identity.Name` 和 `IsInRole()` 去读哪种类型的 claim，下文 JWT 部分会反复遇到这个点。

## 2. 请求管线

```
UseRouting
  → UseCors
  → UseAuthentication
  → UseAuthorization
  → 端点（Controller / Minimal API / Hub）
```

1. **`UseAuthorization()` 必须在 `UseRouting()` 之后**，因为它要读取路由匹配出的端点元数据（`[Authorize]`、`RequireAuthorization()` 等）。
2. **`UseAuthentication()` 必须在需要用户身份的中间件之前**。
3. **`UseCors()` 应在认证授权之前**，否则预检请求（OPTIONS）可能被 401 拦掉。
4. **.NET 7 起的自动添加行为**：`WebApplication` 检测到已注册认证服务时，会自动把认证中间件加在管线最前面；检测到已注册授权服务时，自动把授权中间件加在路由之后。所以只写 `AddAuthentication()` 而不写 `UseAuthentication()` 也能工作。需要精确控制顺序时仍应显式调用，显式调用后框架不会重复添加。
5. 授权中间件只是**读取端点上的授权元数据并执行**。`[Authorize]` 和 `RequireAuthorization()` 本身不做判断，只是打标记。

## 3. 认证（Authentication）

### 3.1 核心抽象：Scheme 与 Handler

- **Scheme（方案）**：一个名字，对应一个 `IAuthenticationHandler` 实现和它的选项，例如 `"Bearer"`、`"Cookies"`、`"OpenIdConnect"`。
- **Handler** 实现这些动作：
  - `AuthenticateAsync`：从请求里读凭证，产出 `AuthenticateResult`（含 `ClaimsPrincipal`）。
  - `ChallengeAsync`：要求客户端提供凭证（401 或重定向到登录页）。
  - `ForbidAsync`：拒绝访问（403 或重定向到拒绝页）。
  - 可选的 `SignInAsync` / `SignOutAsync`（Cookie、OIDC 这类有会话的方案）。

### 3.2 默认方案

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = "Cookies";               // 兜底
    options.DefaultAuthenticateScheme = "Bearer";    // 单独覆盖 Authenticate
    options.DefaultChallengeScheme = "OpenIdConnect";
    options.DefaultForbidScheme = "Cookies";
});
```

解析规则：具体的 `DefaultXxxScheme` 优先，没设则回退到 `DefaultScheme`。**只注册了一个方案时**，框架会自动把它当作默认方案；注册了多个又没设默认，运行时会报“没有指定默认方案”之类的错误。

认证中间件每个请求会用 `DefaultAuthenticateScheme` 认证一次并填充 `HttpContext.User`。

### 3.3 多方案共存

场景：同一个应用既有 API（Bearer）又有网页（Cookie），或者有两套不同来源的 token。

**做法一：端点上指定方案**

```csharp
[Authorize(AuthenticationSchemes = "Bearer")]
public class ApiController : ControllerBase { }
```

指定后，授权时会用该方案重新认证出用户，**覆盖** `HttpContext.User`。

**做法二：策略里指定方案**

```csharp
options.AddPolicy("ApiOnly", p => p
    .AddAuthenticationSchemes("Bearer")
    .RequireAuthenticatedUser());
```

**做法三：Policy Scheme 动态转发**

```csharp
.AddPolicyScheme("Smart", "Smart", o =>
{
    o.ForwardDefaultSelector = ctx =>
        ctx.Request.Headers.Authorization.ToString().StartsWith("Bearer ")
            ? "Bearer" : "Cookies";
});
```

把 `DefaultScheme` 设为 `"Smart"`，由它按请求特征选实际方案。

### 3.4 JWT Bearer 详解

```csharp
builder.Services.AddAuthentication("Bearer")
    .AddJwtBearer("Bearer", options =>
    {
        options.Authority = "https://idp.example.com/realms/demo"; // 元数据与公钥来源
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidIssuer = "https://idp.example.com/realms/demo",
            ValidateAudience = true,
            ValidAudience = "my-api",
            ClockSkew = TimeSpan.FromMinutes(1),
            NameClaimType = "preferred_username",
            RoleClaimType = "roles",
        };
    });
```

**它验证什么**（`TokenValidationParameters` 里没写的项取默认值，默认大多开启）：

| 检查项 | 参数 | 默认 | 说明 |
|--------|------|------|------|
| 签名 | `ValidateIssuerSigningKey` / `RequireSignedTokens` | 开 | 公钥来自 `Authority` 的 `.well-known/openid-configuration` → JWKS，自动缓存和轮换 |
| Issuer | `ValidateIssuer` | 开 | 需要 `ValidIssuer(s)`，或能从 `Authority` 元数据推出 |
| Audience | `ValidateAudience` | 开 | 需要 `ValidAudience(s)`。关闭它意味着**同一 IdP 签发给其他应用的 token 也能通过** |
| 有效期 | `ValidateLifetime` | 开 | 检查 `exp` / `nbf`，`ClockSkew` 默认 5 分钟 |
| 算法 | `ValidAlgorithms` | 不限 | 可显式收紧 |

**`Authority` 与 `MetadataAddress`**：前者是 IdP 根地址，框架据此拼出元数据地址；后者可直接指定元数据 URL。开发环境用 http 时需要 `RequireHttpsMetadata = false`，生产不要这样做。

**本地验签的固有特性**：每个请求只做本地密码学校验，不会去问 IdP。因此：
- 用户被禁用、登出、token 被撤销后，已签发的 access token 在过期前仍然有效；
- 缓解手段：缩短 access token 寿命、用 refresh token 续期、高敏感操作走 token introspection、维护 jti 黑名单（有状态，每次要查）。

**Claim 名称映射（高频坑）**

- 传统 `JwtSecurityTokenHandler` 默认会把部分 JWT 短名映射成 .NET 的长 URI（如 `sub` → `ClaimTypes.NameIdentifier`，`role` → `ClaimTypes.Role`），由 `MapInboundClaims`（默认 true）控制。
- .NET 8 起 JwtBearer 默认使用 `JsonWebTokenHandler`，行为与旧 handler 有差异，升级时 claim 名称可能变化。需要稳定命名时，显式设置 `MapInboundClaims = false` 并按原始名称读取，或显式指定 `NameClaimType` / `RoleClaimType`。
- 症状：`[Authorize(Roles = "Admin")]` 永远不通过，`User.Identity.Name` 为空。原因几乎都是 `RoleClaimType` / `NameClaimType` 与 token 里的 claim 名对不上。

**嵌套角色 claim**：部分 IdP 默认把角色放在嵌套 JSON（如 `realm_access.roles`、`resource_access.<client>.roles`），而不是顶层 `roles`。两种处理方式：
1. 在 IdP 侧加 mapper，把角色输出为顶层 claim；
2. 在后端用 `IClaimsTransformation` 或 `OnTokenValidated` 把嵌套内容展开成标准 role claim。

**WebSocket / SignalR 的 token 传递**

浏览器的 WebSocket 无法设置 `Authorization` 头，常见做法是在 query 里带 `access_token`，再在 `OnMessageReceived` 里手动取：

```csharp
options.Events = new JwtBearerEvents
{
    OnMessageReceived = ctx =>
    {
        var token = ctx.Request.Query["access_token"];
        if (!string.IsNullOrEmpty(token) && ctx.HttpContext.Request.Path.StartsWithSegments("/hubs"))
            ctx.Token = token;
        return Task.CompletedTask;
    }
};
```

注意：放进 URL 的 token 会被反向代理、网关、访问日志记录。应只对特定路径启用，并尽量缩短有效期。

**JwtBearer 事件**

| 事件 | 典型用途 |
|------|----------|
| `OnMessageReceived` | 从非标准位置取 token（query、cookie） |
| `OnTokenValidated` | 校验通过后补充/修改 claim，做额外校验（如用户是否被本地禁用） |
| `OnAuthenticationFailed` | 记录失败原因（不要写敏感信息） |
| `OnChallenge` | 自定义 401 响应体（调用 `HandleResponse()` 阻止默认行为） |
| `OnForbidden` | 自定义 403 响应体 |

### 3.5 Claims Transformation

`IClaimsTransformation.TransformAsync` 用来在认证成功后给 `ClaimsPrincipal` 追加 claim，例如从数据库补充应用内角色。

```csharp
public class AppClaimsTransformation(IRoleStore store) : IClaimsTransformation
{
    public async Task<ClaimsPrincipal> TransformAsync(ClaimsPrincipal principal)
    {
        if (principal.HasClaim(c => c.Type == "app_role")) return principal; // 幂等
        var id = new ClaimsIdentity();
        foreach (var r in await store.GetRolesAsync(principal.FindFirstValue("sub")!))
            id.AddClaim(new Claim("app_role", r));
        principal.AddIdentity(id);
        return principal;
    }
}
```

- **每次调用 `AuthenticateAsync` 都会执行**，一个请求内可能多次，所以必须**幂等**，否则 claim 会重复。
- 里面查库要考虑缓存，否则每个请求至少一次数据库访问。
- 变化频繁的数据不一定适合塞进 token，放在后端查询更灵活（见 §6.2）。

### 3.6 Cookie、OpenID Connect、内置 Identity（简述）

- **Cookie 方案**：登录后签发加密的认证 cookie，之后每个请求靠 cookie 重建用户。需关注 `SameSite`、`HttpOnly`、`Secure`、滑动过期，以及 CSRF（Cookie 方案天然有 CSRF 风险，Bearer 则没有这类问题）。
- **OpenID Connect**：网页应用把登录委托给 IdP。常见组合是 `Cookie`（本地会话）+ `OpenIdConnect`（Challenge 时跳转到 IdP）。API 一般只用 JwtBearer 验证 IdP 签发的 token。
- **内置 Identity**（`AddIdentity` / `AddIdentityApiEndpoints`）：用户表、密码哈希、锁定、双因素等，适合自己管理用户的应用；使用外部 IdP 时通常不需要。

## 4. 授权（Authorization）

### 4.1 核心概念

| 概念 | 作用 |
|------|------|
| **Requirement** | 一条具体要求，实现 `IAuthorizationRequirement`，只含数据，不含逻辑 |
| **Handler** | `AuthorizationHandler<TRequirement>`，判断 Requirement 是否满足 |
| **Policy** | 有名字的 Requirement 集合，**全部满足才通过（且）** |
| **IAuthorizationService** | 评估“用户 + 资源（可选）+ 策略/要求”的入口 |
| **IAuthorizationPolicyProvider** | 按名字提供策略（默认从 `AuthorizationOptions` 取） |
| **授权中间件** | 读取端点元数据，调用上述组件，失败时触发 Challenge 或 Forbid |

### 4.2 `[Authorize]` 的几种形态

```csharp
[Authorize]                                      // 默认策略：必须已认证
[Authorize(Roles = "Admin,Manager")]             // 角色：逗号 = 或
[Authorize(Policy = "CanEdit")]                  // 命名策略
[Authorize(AuthenticationSchemes = "Bearer")]    // 指定认证方案
[AllowAnonymous]                                 // 覆盖上面所有要求
```

- 叠加多个 `[Authorize]` 特性 = **且**。
- 不带参数的 `[Authorize]` 使用 **DefaultPolicy**，默认只有一条：`RequireAuthenticatedUser()`，即“已认证就放行”。
- `[AllowAnonymous]` 优先于任何 `[Authorize]`，包括 FallbackPolicy。
- 类上和方法上都有标记时，两者都生效（且）；方法上写 `[AllowAnonymous]` 可以放行。

Minimal API / 路由组写法：

```csharp
app.MapGet("/x", () => "ok").RequireAuthorization("CanEdit");
app.MapGroup("/admin").RequireAuthorization("AdminOnly");
app.MapControllers().RequireAuthorization();   // 给所有控制器端点加默认要求
```

### 4.3 基于角色（Role-based）

```csharp
[Authorize(Roles = "Admin")]
[Authorize(Roles = "Auditor")]     // 两个特性叠加 = 要同时拥有两个角色
```

- 底层：`Roles = ...` 会被转成带 `RolesAuthorizationRequirement` 的策略，所以**角色授权是策略授权的特例**，使用时基本不用自己写 Handler。
- 判断依赖 `User.IsInRole()`，即读取 `RoleClaimType` 类型的 claim。
- 优点：简单直观。局限：角色名散落在代码里；角色随权限种类膨胀；无法表达“对某个具体资源”的权限。

### 4.4 基于策略（Policy-based）

**内置的简单策略（无需 Handler）**

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly",   p => p.RequireRole("Admin"));
    options.AddPolicy("HasEmployee", p => p.RequireClaim("employee_id"));
    options.AddPolicy("Vip",         p => p.RequireClaim("tier", "gold", "platinum")); // 值为其一
    options.AddPolicy("Risk",        p => p.RequireAssertion(ctx =>
        ctx.User.HasClaim("dept", "risk") || ctx.User.IsInRole("Admin")));
});
```

`RequireAssertion` 适合简单的“或 / 且”组合；它的 lambda **拿不到 DI 服务**，需要查库时必须写 Handler。

**自定义 Requirement + Handler**

```csharp
public sealed class MinimumAgeRequirement(int minimumAge) : IAuthorizationRequirement
{
    public int MinimumAge { get; } = minimumAge;
}

public sealed class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context, MinimumAgeRequirement requirement)
    {
        var birth = context.User.FindFirst("birthdate")?.Value;
        if (birth is not null && /* 计算年龄 >= requirement.MinimumAge */ true)
            context.Succeed(requirement);
        return Task.CompletedTask;
    }
}

builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();
builder.Services.AddAuthorization(o =>
    o.AddPolicy("Adult", p => p.AddRequirements(new MinimumAgeRequirement(18))));
```

**Handler 的判定规则（最容易搞错）**

| 操作 | 含义 |
|------|------|
| `context.Succeed(req)` | 该 Requirement 满足 |
| 什么都不调用 | 不满足，但**不是硬失败**，其他 Handler 仍可让它通过 |
| `context.Fail()` | **硬失败**，整个策略直接不通过，即使别的 Handler 调了 Succeed |

- 同一个 Requirement 可以有多个 Handler，任意一个 `Succeed` 即满足（除非有人 `Fail`）。这是实现“或”逻辑的标准方式。
- 一般只在满足时 `Succeed`，不满足就什么都不做；只有需要一票否决时才用 `Fail`。
- 一个 Handler 也可以同时处理多个 Requirement（直接实现 `IAuthorizationHandler`，遍历 `context.PendingRequirements`）。
- `AuthorizationOptions.InvokeHandlersAfterFailure`（默认 true）：某个 Handler `Fail` 后，其余 Handler 是否继续执行。
- 没有任何 Handler 去 `Succeed` 的 Requirement 视为不满足，策略随之失败。

**Handler 的生命周期**

- Handler 通过 DI 创建，可以注入 `DbContext`、缓存等。
- 要注入 Scoped 服务时，Handler 应注册为 **Scoped**，不能是 Singleton（Singleton 注入 Scoped 是典型的捕获依赖错误）。
- 只依赖 `context.User` 的纯逻辑 Handler 用 Singleton 即可。

**什么时候需要写 Handler**

| 需求 | 是否写 Handler |
|------|----------------|
| claim 存在或等于某值 | 不用，`RequireClaim` |
| 某角色或几个角色之一 | 不用，`RequireRole` |
| 简单“或 / 且”组合 | 不用，`RequireAssertion` |
| 逻辑复杂、要复用、要单测 | 要 |
| 要注入服务、查库或缓存 | 要 |
| 判断依赖具体资源对象 | 要，并配合资源授权 |

### 4.5 动态策略与“权限即特性”

权限名很多（`order:read`、`order:write` …）时，逐个 `AddPolicy` 很繁琐。两种常见做法：

**自定义 `IAuthorizationPolicyProvider`**：根据 `[Authorize(Policy = "perm:order:write")]` 里的名字动态构建策略。

```csharp
public sealed class PermissionPolicyProvider(IOptions<AuthorizationOptions> options)
    : DefaultAuthorizationPolicyProvider(options)
{
    public override async Task<AuthorizationPolicy?> GetPolicyAsync(string policyName)
    {
        if (policyName.StartsWith("perm:", StringComparison.Ordinal))
            return new AuthorizationPolicyBuilder()
                .AddRequirements(new PermissionRequirement(policyName["perm:".Length..]))
                .Build();
        return await base.GetPolicyAsync(policyName);
    }
}
```

**自定义特性封装**：`[HasPermission("order:write")]` 继承 `AuthorizeAttribute`，在构造函数里设置 `Policy`，业务代码读起来更直观。

### 4.6 基于资源的授权（Resource-based）

判断依赖具体对象（例如“只能编辑自己创建的文档”）时，端点入口处的策略拿不到对象，必须在取到对象之后手动调用：

```csharp
public class DocController(IAuthorizationService auth, IDocRepo repo) : ControllerBase
{
    public async Task<IActionResult> Edit(int id)
    {
        var doc = await repo.GetAsync(id);
        var result = await auth.AuthorizeAsync(User, doc, "EditPolicy");
        if (!result.Succeeded) return Forbid();
        // ...
    }
}
```

对应的 Handler 继承 `AuthorizationHandler<TRequirement, TResource>`，通过 `context.Resource` 读取对象。

**操作型 Requirement**：内置 `OperationAuthorizationRequirement`，表达“对某类资源的某个操作”：

```csharp
public static class Operations
{
    public static readonly OperationAuthorizationRequirement Read   = new() { Name = nameof(Read) };
    public static readonly OperationAuthorizationRequirement Update = new() { Name = nameof(Update) };
}
await auth.AuthorizeAsync(User, doc, Operations.Update);
```

适合权限模型是“资源类型 × 操作”的场景。

### 4.7 DefaultPolicy 与 FallbackPolicy

```csharp
builder.Services.AddAuthorization(o =>
{
    o.DefaultPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser().Build();            // 无参 [Authorize] 用它
    o.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser().Build();            // 没有任何授权元数据的端点用它
});
```

- **DefaultPolicy**：给无参 `[Authorize]` 用。
- **FallbackPolicy**：端点**没有任何授权元数据**时才生效，用于“默认拒绝，显式开放”的安全姿态；要开放的端点需要 `[AllowAnonymous]`。

### 4.8 自定义 401 / 403 响应

授权失败时默认调用 Challenge / Forbid，响应形式由认证方案决定（JwtBearer 返回空 body 的 401 / 403）。想统一返回 JSON 错误体：

- 401：JwtBearer 的 `OnChallenge` 事件。
- 403 以及整体行为：替换 `IAuthorizationMiddlewareResultHandler`。

```csharp
public sealed class JsonAuthResultHandler : IAuthorizationMiddlewareResultHandler
{
    private readonly AuthorizationMiddlewareResultHandler _default = new();

    public async Task HandleAsync(RequestDelegate next, HttpContext ctx,
        AuthorizationPolicy policy, PolicyAuthorizationResult result)
    {
        if (result.Forbidden)
        {
            ctx.Response.StatusCode = StatusCodes.Status403Forbidden;
            await ctx.Response.WriteAsJsonAsync(new { error = "forbidden" });
            return;
        }
        await _default.HandleAsync(next, ctx, policy, result);
    }
}
builder.Services.AddSingleton<IAuthorizationMiddlewareResultHandler, JsonAuthResultHandler>();
```

### 4.9 MVC 过滤器与端点授权的关系

- 现代 ASP.NET Core 中，MVC 里的 `[Authorize]` 会被转成端点元数据，由**授权中间件**处理。
- 因此**忘了 `UseAuthorization()` 会让授权失效**。排查“加了 `[Authorize]` 没生效”时，先确认中间件顺序。
- 也可以在过滤器、服务层里直接调用 `IAuthorizationService`，授权不必只发生在入口。

## 5. Challenge 与 Forbid

两个动作定义在认证方案的 handler 上，授权中间件失败时调用；策略本身只返回“通过 / 不通过”。

| | Challenge | Forbid |
|---|---|---|
| 含义 | 你没有证明身份，请先认证 | 我知道你是谁，但你无权访问 |
| 触发时机 | 匿名用户访问受保护资源；token 缺失、无效或过期 | 已认证用户不满足授权要求 |
| 典型状态码 | 401 | 403 |
| API | `HttpContext.ChallengeAsync(scheme)`；Controller 中 `Challenge()` | `HttpContext.ForbidAsync(scheme)`；Controller 中 `Forbid()` |

授权中间件的选择逻辑：用户**未认证** → Challenge；**已认证**但要求不满足 → Forbid。401 / 403 的区分由框架自动决定。

**不同方案的具体表现**

| 方案 | Challenge | Forbid |
|------|-----------|--------|
| JwtBearer | 401 + `WWW-Authenticate: Bearer`（token 无效时带 `error="invalid_token"`） | 403 |
| Cookie | 302 跳转到登录页（`LoginPath`） | 302 跳转到拒绝页（`AccessDeniedPath`） |
| OpenID Connect | 重定向到 IdP 登录页 | 通常委托给 cookie 方案处理 |

这就是网页应用访问受保护页面会跳登录页，而纯 API 只回 401 的原因。

> 容易混淆：业务代码里抛出“无权限”异常、再由异常过滤器转成 403，**不经过**框架的 Forbid 机制，只是语义一致。

## 6. 设计层面的选择

### 6.1 授权规则放在哪里

| 位置 | 适合 | 局限 |
|------|------|------|
| 端点入口（`[Authorize]` + 策略） | 只依赖用户身份的规则：角色、claim、简单权限 | 拿不到请求体内容和业务对象 |
| 业务代码中调用 `IAuthorizationService` | 依赖具体资源对象的规则 | 要在每处显式调用，容易漏 |
| 服务层 / 横切机制（过滤器、装饰器、拦截器） | 权限依赖请求内容、要读业务库、需要统一审计 | 要自己维护，享受不到框架的元数据与诊断 |

没有绝对对错：规则越依赖请求内容和业务数据，越适合下沉到业务层；越只看身份，越适合放在入口。无论放哪里，都应保证**默认拒绝**（FallbackPolicy 或全局要求），避免新端点漏标就裸奔。

### 6.2 权限数据放 token 里还是后端查

| | 放 token（claim） | 后端查询 |
|---|---|---|
| 优点 | 无额外查询，授权快 | 变更即时生效，可细粒度，可审计 |
| 缺点 | token 体积膨胀；变更要等 token 过期；撤销困难 | 每次请求（或有缓存）要查库 |
| 适合 | 粗粒度、稳定的信息（身份、租户、少量角色） | 细粒度、易变的权限 |

折中：token 只放稳定身份，权限在后端按用户标识查询并缓存，缓存 TTL 要短。

### 6.3 其他实践建议

- **验证 audience**：除非有充分理由，不要关闭 `ValidateAudience`。
- **限定允许的签名算法**。
- **缩短 access token 寿命**，配合 refresh token；高风险操作考虑二次校验。
- **不要在日志里记录 token、完整 claim 或敏感信息**，`OnAuthenticationFailed` 里尤其注意。
- **不要把 token 放进 URL**，除非万不得已（如 WebSocket），并限制范围、缩短寿命。
- **API 用 Bearer、网页用 Cookie**，混用时别忽视 CSRF。
- **启动期校验配置**：认证方案依赖的 Authority、密钥等缺失时，尽早让应用启动失败，而不是运行时每个请求报错。
- **授权失败要可观测**：记录谁、访问什么、被哪个要求拒绝（不含敏感信息）。

## 7. 测试

用 `WebApplicationFactory<T>` 做集成测试时，通常不去拿真实 IdP 的 token，而是注册一个测试用认证方案：

```csharp
public sealed class TestAuthHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options,
    ILoggerFactory logger, UrlEncoder encoder)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        var identity = new ClaimsIdentity(
            [new Claim("sub", "test-user"), new Claim(ClaimTypes.Role, "Admin")], "Test");
        var ticket = new AuthenticationTicket(new ClaimsPrincipal(identity), "Test");
        return Task.FromResult(AuthenticateResult.Success(ticket));
    }
}

// 在 WebApplicationFactory.ConfigureWebHost 中
services.AddAuthentication("Test")
        .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>("Test", _ => { });
```

- 授权 Handler 可以脱离 HTTP 单测：构造 `AuthorizationHandlerContext` 直接调用 `HandleAsync`。
- 至少覆盖三种情况：未认证（401）、已认证但无权限（403）、有权限（200），否则实现写错时测试仍可能通过。

## 8. 常见坑速查

| 现象 | 常见原因 |
|------|----------|
| 加了 `[Authorize]` 但匿名也能访问 | 缺 `UseAuthorization()`；端点上有 `[AllowAnonymous]`；授权中间件在路由之前 |
| 带了有效 token 仍是 401 | Issuer / Audience 不匹配；token 过期；时钟偏差；`Authority` 取不到元数据；方案不是默认方案 |
| `[Authorize(Roles=...)]` 永远 403 | `RoleClaimType` 没对上；角色在嵌套 claim 里；`MapInboundClaims` 导致名称变化 |
| `User.Identity.Name` 为空 | `NameClaimType` 没配；claim 映射变化 |
| `IsAuthenticated` 为 false | 手工构造 identity 时没传 authenticationType |
| 多方案时报“没有默认方案” | 注册了多个方案但没设 `DefaultScheme`，端点上也没指定方案 |
| claim 重复出现 | `IClaimsTransformation` 不幂等 |
| Handler 注入服务报生命周期错误 | Singleton Handler 注入了 Scoped 服务 |
| 预检请求 401 | `UseCors()` 在认证授权之后 |
| 策略总失败，但某个 Handler 明明会通过 | 同策略里另一个 Requirement 没有 Handler 去 `Succeed` |
| 升级 .NET 后 claim 名变了 | 默认 token handler 变化，显式配置 `MapInboundClaims` 与 claim 类型 |

## 9. 一页速查

```
认证：谁？            AddAuthentication + AddJwtBearer/AddCookie/AddOpenIdConnect
                      → HttpContext.User（ClaimsPrincipal）
授权：能不能？        AddAuthorization + [Authorize]/RequireAuthorization
                      → Policy = Requirement(s) + Handler(s)
失败：                未认证 → Challenge → 401/重定向登录
                      已认证但不满足 → Forbid → 403/重定向拒绝页
默认拒绝：            FallbackPolicy + [AllowAnonymous] 显式开放
自定义响应：          OnChallenge / OnForbidden / IAuthorizationMiddlewareResultHandler
依赖资源对象：        IAuthorizationService.AuthorizeAsync(User, resource, requirement)
补充 claim：          IClaimsTransformation（幂等）或 OnTokenValidated
```
