In your ```Startup.cs``` add the libraries dependencies using the ```IServiceCollection``` extension method.

```
public void ConfigureServices(IServiceCollection services)
{
	...
	
	services.AddMvc(options =>
	{
		options.Filters.Add(new MetricsResourceFilter(new DefaultRouteTemplateResolver()));
	});
	
	service.AddMetrics()
	       .AddAllPerformanceCounters()
               .AddHealthChecks()
	...
}
```

Then in your ```Startup.cs``` add the required ASP.NET Middleware

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
	...
	app.UseMetrics();
	
	app.UseMvc(routes => {
		routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
	});
	...
}
```

## Default Endpoints

- /ping: Used to determine if you can get a successful pong response
- /json: Renders all registered metrics in json format
- /metrics-visual: Renders a UI showing metrics in realtime
- /metrics-text: Renders registered metrics in a human readable format 
- /health: Executes all health checks registered to determine the health of the application

## Samples

- [MVC Website](https://github.com/alhardy/aspnet-metrics/tree/master/src/Mvc.Sample)
- [Web API](https://github.com/alhardy/aspnet-metrics/tree/master/src/Api.Sample)
- [Health Checks](https://github.com/alhardy/aspnet-metrics/tree/master/src/HealthCheck.Samples)