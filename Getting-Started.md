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