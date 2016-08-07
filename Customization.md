This library registers default settings which can be customize. These settings include:

- Enabling/disabling each of the endpoints mentioned above
- Changing path string of each of the endpoints mentioned above
- Adding additional regular expressions to ignore requires from being monitored 
- Creating a custom implementation of the ```AspNet.Metrics.Infrastructure.IRouteNameResolver```, which is used to determine the route template of the current request and is then used as the name of the metric

*Example:*

```
	public void ConfigureServices(IServiceCollection services)
	{
		...
		service
                       .AddMetrics(options =>
                       {
                            options.MetricsVisualisationEnabled = false;
                            options.MetricsEndpoint = new PathString("/metrics");                    
                       })
		       .AddAllPerformanceCounters()
           	       .AddHealthChecks()
		...
	}
```
