🛠️ Paso 1: Crear y registrar la aplicación en Azure Entra ID
Ingresa al Azure Portal y abre Azure Entra ID.
![1](ReadmeAssets%2F01%20azure%20instrucciones.png)

Ve a App registrations / Registros de Aplicaciones → New registration / Nuevo Registro.
![2](ReadmeAssets%2F02%20azure%20instrucciones.png)
![3](ReadmeAssets%2F03%20azure%20instrucciones.png)
Completa:

Name: Nombre de tu aplicación (ej. AzureDemo).

Supported account types: Selecciona Accounts in this organizational directory only.

Redirect URI: agrega https://localhost:5001/signin-oidc (ajusta según tu puerto).

Haz clic en Register.
![4](ReadmeAssets%2F04%20azure%20instrucciones.png)
Copia el Application (client) ID, el Directory (tenant) ID.
![6](ReadmeAssets%2F06%20azure%20instrucciones.png)


📦 Paso 4: Integrar en tu proyecto .NET Core MVC
Instala los paquetes NuGet:

``dotnet add package Microsoft.Identity.Web
dotnet add package Microsoft.Identity.Web.DownStreamApi
dotnet add package Microsoft.Identity.Web.UI``
![7](ReadmeAssets%2F07%20azure%20instrucciones.png)

En appsettings.json, agrega:


``"AzureAd": {
  "Instance": "https://login.microsoftonline.com/",
  "Domain": "tu-dominio.onmicrosoft.com",
  "TenantId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "ClientId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "ClientSecret": "tu-secreto",
  "CallbackPath": "/signin-oidc"
}``

En Program.cs:


``builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("AzureAd"));

builder.Services.AddControllersWithViews()
    .AddMicrosoftIdentityUI();``
![8](ReadmeAssets%2F08%20azure%20instrucciones.png)

🔐 Paso 5: Habilitar MFA con Microsoft Authenticator
En Azure Entra ID → Security → Authentication methods:
![9](ReadmeAssets%2F09%20azure%20instrucciones.png)
Habilita Microsoft Authenticator como método principal.
![10](ReadmeAssets%2F10%20azure%20instrucciones.png)

En Conditional Access → Policies:

Crea una política que requiera Multi-Factor Authentication para tu aplicación.

Aplica la política a todos los usuarios o grupos específicos.
![11](ReadmeAssets%2F11%20azure%20instrucciones.png)
Los usuarios deberán registrar Microsoft Authenticator en su dispositivo al iniciar sesión por primera vez.

⚙️ Paso 6 (Extra):
Es posible iniciar una campaña para que los usuarios tengan la oportudida de ajustarsea a los nuevos requerimientos de seguridad.
![12](ReadmeAssets%2F12%20azure%20instrucciones.png)

<video width="800" height="400" controls>
  <source src="ReadmeAssets/Video1.mp4" type="video/mp4"/>
  your browser doesa not support Video
</video>

<video width="800" height="400" controls>
  <source src="ReadmeAssets/Video2.mp4" type="video/mp4"/>
  your browser doesa not support Video
</video>
