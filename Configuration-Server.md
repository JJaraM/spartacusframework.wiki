# How to auto-configure
The auto-configuration module that I used for this is `spartacusframework-configuration-client`.

This module is going to use the `spring.factories` that is located under `src/main/resources/META-INF`

Example of how works:
```java
@Primary
@ConditionalOnMissingBean
@Bean open fun configClientProperties(): ConfigClientProperties? {
   var configClientProperties = ConfigClientProperties(this.environment)
   configClientProperties.isEnabled = systemOfBool("spring.cloud.config.enabled", true)
   configClientProperties.uri = systemOfStringArray("spring.cloud.config.uri", "https://pr-microservice-config-server.herokuapp.com")
   configClientProperties.label = systemOf("spring.cloud.config.label", "master")
   configClientProperties.isFailFast = systemOfBool("spring.cloud.config.fail-fast", true)
   return configClientProperties
}
```

If there is not value define by the application we are going to run some default values, so in this way everything work smoothly