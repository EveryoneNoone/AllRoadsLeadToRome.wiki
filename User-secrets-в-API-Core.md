# User Secrets в API Core: Как Это Работает и Как Пользоваться

[Safe storage of app secrets in development in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-8.0&tabs=windows)

User secrets в API Core используются для хранения конфиденциальной информации, такой как API ключи, пароли и другие чувствительные данные, которые не должны быть включены в код. Это особенно важно для проектов с открытым исходным кодом или в командах, где требуется защищать доступ к критическим ресурсам.

## Основные Концепции

1. **Хранение Секрета**:
   - Секреты сохраняются в зашифрованном виде, чтобы предотвратить несанкционированный доступ.
   - Каждый секрет имеет уникальный ключ, который используется для его извлечения.

2. **Доступ к Секретам**:
   - Приложение или пользователь может получить доступ к секрету, используя API или интерфейс командной строки.
   - Доступ к секретам обычно ограничен ролями и правами доступа, чтобы только авторизованные пользователи могли их использовать.

3. **Управление Секретами**:
   - Секреты можно обновлять, удалять или заменять по мере необходимости.

## Как Пользоваться User Secrets

### 1. Инициализация Хранения Секретов
Для инициализации хранения секретов в проекте используется команда:

```sh
dotnet user-secrets init
```

Эта команда создает файл `secrets.json` в каталоге проекта, который будет использоваться для хранения секретов.

### 2. Добавление Секрета
Чтобы добавить секрет в проект, используется команда:

```sh
dotnet user-secrets set "ApiKey" "YourSecretApiKey"
```

Эта команда добавляет секрет с ключом `ApiKey` и значением `YourSecretApiKey`.

### 3. Получение Секрета в Коде
Для получения секрета в коде используется конфигурационный API:

```csharp
var builder = new ConfigurationBuilder()
    .AddUserSecrets<Startup>(); // где Startup — класс вашего проекта

var configuration = builder.Build();
string apiKey = configuration["ApiKey"];
```

Этот код загружает секреты из `secrets.json` и предоставляет доступ к ним через объект конфигурации.

### 4. Управление Секретами
Для управления секретами можно использовать следующие команды:

- **Просмотр Всех Секретов**:
  ```sh
  dotnet user-secrets list
  ```

- **Удаление Секрета**:
  ```sh
  dotnet user-secrets remove "ApiKey"
  ```

- **Очистка Всех Секретов**:
  ```sh
  dotnet user-secrets clear
  ```

## Пример Использования
Предположим, вам нужно сохранить и использовать секретный ключ API в вашем приложении ASP.NET Core. Вот как это можно сделать:

1. Инициализируйте хранение секретов в проекте:
   ```sh
   dotnet user-secrets init
   ```

2. Добавьте секретный ключ API:
   ```sh
   dotnet user-secrets set "ApiKey" "12345-abcde-67890"
   ```

3. Используйте секретный ключ в коде:
   ```csharp
   public class Startup
   {
       public Startup(IConfiguration configuration)
       {
           Configuration = configuration;
       }

       public IConfiguration Configuration { get; }

       public void ConfigureServices(IServiceCollection services)
       {
           var apiKey = Configuration["ApiKey"];
           // Используйте apiKey в вашем коде
       }

       public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
       {
           // Конфигурация приложения
       }
   }
   ```