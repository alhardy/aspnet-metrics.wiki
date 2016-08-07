Metrics reports can be configured using the MetricsOptions class in your `startup.cs`

Example using the [InfluxDB Reporter](https://github.com/mnadel/metrics.net.influxdb), you can than plug this in as a datasource in [Grafana](http://grafana.org/) to plot all your metrics as shown below the code sample.

See [here](https://github.com/Recognos/Metrics.NET/wiki/Metrics-Reporting) for more details on Metrics.NET reporters

```
public void ConfigureServices(IServiceCollection services)
        {
            services
                .AddLogging()
                .AddRouting(options => { options.LowercaseUrls = true; });

            services.AddMvc(options =>
            {
                options.Filters.Add(new MetricsResourceFilter(new DefaultRouteTemplateResolver()));
            });

            services
                .AddMetrics(options =>
                {
                    options.MetricsVisualisationEnabled = false;
                })
                .AddAllPerforrmanceCounters()
                .AddHealthChecks()
                .AddReporter(reporter =>
                {
                    reporter.WithInflux("127.0.0.1", 8086, "{db_username}", "{db_password}", "{db_name}", TimeSpan.FromSeconds(5));
                });
        }
```

![Grafana](https://i.imgur.com/Ih6JUxo.png)

