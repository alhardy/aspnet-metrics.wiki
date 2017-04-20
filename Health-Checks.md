# No longer maintained, instead see - https://github.com/alhardy/AppMetrics/

Health checks are automatically registered, any class which inherits ```Metrics.Core.HealthCheck``` will be registered with the metrics context and results displayed to the /health endpoint. Health checks can by ignored by marking them with a ```System.Obsolete``` attribute.

Health checks can live in any assembly referenced by your hosting application and they will also be automatically registered, providing they have a dependency on either [Metrics.NET Library](https://github.com/Recognos/Metrics.NET) or AspNet.Metrics

*Example:*

```
public class SampleHealthCheck : Metrics.Core.HealthCheck
{
    public SampleHealthCheck() : base("Sample Healthy")
    {
    }

    protected override HealthCheckResult Check()
    {
        return HealthCheckResult.Healthy("OK"); 
		// or  return HealthCheckResult.Unhealthy("OOPS");
    }
}
```