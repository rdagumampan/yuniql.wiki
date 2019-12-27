Yuniql on ASP.NET Core allows you to run database migration when the service starts up. This ensures that database is always at latest compatible state before performing operations.

### Setup migration in ASP.NET Core

```csharp
public class Startup
{	
	public void ConfigureServices(IServiceCollection services)
	{
	}

	public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
	{
		if (env.IsDevelopment())
		{
			app.UseDeveloperExceptionPage();
		}

		var configuration = new YuniqlConfiguration
		{
			WorkspacePath = Path.Combine(Environment.CurrentDirectory, "_db"),
			ConnectionString = "Server=localhost,1400;Database=yuniqldb;User Id=SA;Password=P@ssw0rd!",
			AutoCreateDatabase = true
		};
		app.UseYuniql(traceService, configuration);

		app.UseRouting();
		app.UseEndpoints(endpoints =>
		{
			endpoints.MapGet("/", async context =>
			{
				await context.Response.WriteAsync("Hello World!");
			});
		});
	}
}
```

### Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).