[Metrics.NET](https://github.com/Recognos/Metrics.NET) supports registering various Windows System and Application Performance counters. These can be registered using [AspNet.Metrics.PerformanceCounters](https://www.nuget.org/packages/AspNet.Metrics.PerformanceCounters/) `Microsoft.Extensions.DependencyInjection.IServiceCollection` extension methods.

*Example*

```
public void ConfigureServices(IServiceCollection services)
        {
            services
                .AddLogging()
                .AddRouting(options => { options.LowercaseUrls = true; });

            services.AddMvc(options => { options.Filters.Add(new MetricsResourceFilter(new DefaultRouteTemplateResolver())); });

            services
                .AddMetrics()
                .WithAppCounters()
                .WithSystemCounters()
                .AddHealthChecks();
        }
```

In addition to these performance counters we can also use these extension methods to register [ASPNET.Application](https://msdn.microsoft.com/en-us/library/fxk122b4.aspx) and [MsSqlServer.Application](https://msdn.microsoft.com/en-us/library/ms254503(v=vs.110).aspx) Performance Counters. 

*Example*

```
 services
   .AddMetrics()
   .WithApplicationPerforrmanceCounters()
   .WithSqlServerPerformanceCounters();
```